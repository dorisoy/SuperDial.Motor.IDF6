# SuperDial.Motor.IDF6
基于 ESP-IDF v6.0 + ESP32-S3 + LVGL + FOC SimpleFOC 的无刷电机智能旋钮项目

---

## 近期重点修复总结

### 1. FOC 旋钮位置与 UI 亮度值脱同步

**问题现象**：进入亮度 100 后顺时针旋转几圈再逆时针，阻尼/指示卡在错误位置（如 80），而非正常从 99 递减。

**根因分析**：
- `ui_setting.c` 中 `DIAL_STA_RELEASE` 事件处理时，直接将 `param_list.position = current_position` 赋值
- FOC 内部方向与 UI 方向相反（物理 CW = FOC DEC = UI 增），直接赋值导致 RELEASE 后 FOC 重置到错误位置
- 各 icon 的 `num_positions` 未覆盖完整值域（如亮度只配了 100 而非 101）

**修复方案**：
```c
// 统一反向映射公式：FOC_pos = (num_positions - 1) - ui_value
ui_icon[id].param_list.position = (ui_icon[id].param_list.num_positions - 1) - ui_icon[id].current_position;
```
- 修正 `setting_foc_knob_param_lst[]` 所有 icon 的 `num_positions`（亮度=101, 息屏=8, 关机=8, 方向=4, WiFi=3, 首屏=5）
- 统一所有初始化和事件后的 position 赋值为反向映射

**涉及文件**：`main/ui/screens/ui_setting.c`

---

### 2. Endstop 角度无限积累导致反转响应延迟

**问题现象**：在限位位置（如亮度 100）顺时针旋转多圈后逆时针，需要大量"空转"才能触发第一个递减事件。

**根因分析**：
- 当 FOC 位置到达 limit（position=0 或 num_positions-1）时，用户继续旋转方向不变
- `angle_to_detent_center` 不断增大而 `current_detent_center` 保持不变
- 反转时需要"消耗"所有积累角度后才能越过 snap_point 触发 INC/DEC

**修复方案** - Endstop 角度钳位：
```c
// foc_knob.c - 在 snap point 判断之后增加钳位逻辑
if (motor_config->num_positions > 0) {
    if (p_knob->position == 0 && p_knob->angle_to_detent_center > motor_config->position_width_radians) {
        p_knob->current_detent_center = shaft_angle - motor_config->position_width_radians;
        p_knob->angle_to_detent_center = motor_config->position_width_radians;
    } else if (p_knob->position == num_positions - 1 && p_knob->angle_to_detent_center < -motor_config->position_width_radians) {
        p_knob->current_detent_center = shaft_angle + motor_config->position_width_radians;
        p_knob->angle_to_detent_center = -motor_config->position_width_radians;
    }
}
```
- 限制 `angle_to_detent_center` 最大为 ±1 个 `position_width_radians`
- 同步移动 `current_detent_center` 跟随轴角，确保反转 ~1 步即响应

**涉及文件**：`components/foc_knob/foc_knob.c`

---

### 3. LVGL 弧形控件方向与屏幕旋转适配

**问题现象**：Setting 页面弧形进度指示器显示在底部而非顶部，或在不同屏幕旋转下方向混乱。

**根因分析**：
- 项目使用 `esp_lvgl_port` + GC9A01 圆屏，屏幕旋转通过 MADCTL 硬件寄存器完成
- 弧形角度定义在"视觉坐标系"中，**不随** `lv_disp_set_rotation()` 改变
- 之前代码根据 `get_screen_rotation()` 条件切换 `bg_angles`，完全多余且导致错误

**最终结论**：
- `lv_arc_set_bg_angles(arc, 180, 0)` = **永远是视觉顶部半弧**
- `lv_arc_set_bg_angles(arc, 0, 180)` = **永远是视觉底部半弧**
- 不需要根据旋转值切换，硬件旋转已在渲染层处理坐标变换

**修复方案**：
```c
// 统一使用，移除所有旋转条件判断
lv_arc_set_bg_angles(ui_label.arc, 180, 0);
```

**涉及文件**：`main/ui/screens/ui_setting.c`

---

### 4. 旋钮物理方向与 UI 增减方向映射

**问题现象**：顺时针旋转旋钮，UI 亮度值反而减小。

**根因分析**：
- FOC `inc_cb` / `dec_cb` 发布的事件状态与物理旋转方向不匹配
- 3205B 电机 `sensor_direction = CCW`，FOC INC 实际对应物理 CCW

**修复方案**：
- 对调 `foc_knob_inc_cb` 和 `foc_knob_dec_cb` 中发布的 `DIAL_STA_R` / `DIAL_STA_L` 状态
- FOC position 初始化为 `(num_positions-1) - ui_value`，使得物理 CW = FOC DEC = UI 增
- `endstop_strength_unit = 2` 增强限位手感

**涉及文件**：`main/dial/dial.c`, `main/ui/screens/ui_setting.c`

---

### 5. 旋钮交互卡死与全面调优

**问题现象**：
- 开机直接卡死在 USB HID 界面
- 双击返回偶发重启
- 旋钮档位切换不丝滑

**根因与修复**：
| 问题 | 根因 | 修复 |
|------|------|------|
| 卡死在 HID | NVS 残留 `set_frist_screen=1` 直接跳 Screen2 | `ui.c` 移除直跳逻辑，统一走 Screen1 + 光标定位 |
| 双击重启 | `ui_setting.c` 中误写 `esp_restart()` | 删除该调用 |
| 旋转不丝滑 | `snap_point=1.1` 门槛过高 | 全局统一为 `0.55` |
| 默认首页错误 | `nvs_data.c` 默认值不合理 | 默认 `SET_NVS_FIRST_SCREEN=3` (HOME) |

**涉及文件**：`main/ui/ui.c`, `main/ui/screens/ui_setting.c`, `main/nvs_data/nvs_data.c`

---

### 6. WiFi 配网页面功能增强

**新增功能**：
1. **图片持久化预览** - 上传后存入 SPIFFS，重启后页面仍可显示
2. **二维码嵌入** - "关于"TAB 内嵌 `dorisoy88` SVG 二维码
3. **配置自动回填** - WiFi SSID/密码、MQTT 连接参数页面加载时自动填充
4. **自定义 MQTT/HID 数据加载** - 已保存的自定义条目在页面打开时重建

**服务端新增端点**：
| 端点 | 方法 | 功能 |
|------|------|------|
| `/image/*` | GET | 从 SPIFFS 读取已上传图片（PNG/JPEG） |
| `/get_config` | GET | 从 NVS 读取 WiFi + MQTT 配置返回 JSON |
| `/get_file/*` | GET | 从 SPIFFS 读取自定义 MQTT/HID JSON 数据 |

**前端逻辑**：
- `DOMContentLoaded` 事件中依次 fetch 图片、配置、自定义数据
- 自动重建表单 DOM 并填充已保存值

**涉及文件**：`main/wifi/web_server.c`, `main/wifi/index.html`

---

## 关键设计约定

| 约定 | 说明 |
|------|------|
| FOC 方向映射 | `FOC_pos = (num_positions-1) - ui_value`，物理 CW = UI 增 |
| 软限位行为 | 允许超过 limit 旋转，松手电机弹回（proportional restoring torque） |
| Endstop 力度 | `endstop_strength_unit = 2`（所有 Setting 子菜单） |
| snap_point | 统一 `0.55`（半步触发，丝滑响应） |
| 弧形方向 | 固定 `bg_angles(180, 0)` = 视觉顶部半弧，无需旋转条件判断 |
| 字体样式 | 亮度数值使用 `style.font20`（20px smileysans） |

---

## 构建与烧录

```bash
cd superdial
idf.py build
# 烧录（在 build 目录下执行）
cd build
python -m esptool --chip esp32s3 -b 460800 --before default-reset --after hard-reset write-flash "@flash_args"
```

**注意**：`flash_args` 中的 bin 路径为相对路径，必须在 `build/` 目录下执行 esptool。
