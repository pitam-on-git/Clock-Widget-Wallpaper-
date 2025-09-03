# ⏰ Rainmeter Clock Skin

This repository contains a customizable and visually appealing clock skin for [Rainmeter](https://www.rainmeter.net/). The skin displays both the current time and date, featuring modern fonts, shadow effects, and smooth blur for an elegant desktop experience.

---

## 📂 File Overview

- **Clock.ini**  
  The main configuration file for the Rainmeter clock skin.  
  - Displays time in `HH:MM` format.
  - Shows date in `Day Mon DD` format.
  - Uses `SF Pro Display` font for a clean look.
  - Includes shadow and blur effects for readability and style.

---

## 🖥️ Features

- **Customizable Font & Colors:**  
  Easily change font, colors, and effects in the `[Variables]` section.

- **Dynamic Sizing:**  
  Responsive text size for both time and date.

- **Shadow & Blur Effects:**  
  Enhanced visibility with soft shadows and blur.

- **High-Quality Graphics:**  
  Advanced shadow settings for a polished appearance.

---

## ⚙️ Installation

1. **Install Rainmeter:**  
   Download and install [Rainmeter](https://www.rainmeter.net/).

2. **Add the Skin:**  
   - Copy `Clock.ini` to a new folder inside your Rainmeter `Skins` directory (e.g., `Documents\Rainmeter\Skins\ModernClock\`).
   - Open Rainmeter and refresh all skins.
   - Load the `Clock` skin from Rainmeter’s menu.

3. **Customize:**  
   Edit `Clock.ini` to adjust fonts, colors, sizes, and effects as you prefer.

---

## 📝 Configuration Breakdown

### Variables

- `FontName`: Change to your preferred font.
- `TimeSize` / `DateSize`: Adjust text size.
- `FontColor`: RGBA format for text color.
- `FontEffect`: Set to `SHADOW` for shadow effect.

### Graphics

- `Shadows`: Enable/disable shadow rendering.
- `ShadowQuality` and `ShadowDistance`: Control the depth and quality of shadows.

### Measures

- `MeasureTime`: Fetches current time in `%I:%M` format.
- `MeasureDate`: Fetches current date in `%a %b %d` format.

---

## 💡 Example Preview

```
|  Wed Sep 03  |
|   03:25      |
```
*(Font, color, and effects as configured in `Clock.ini`)*

---

## 🗒️ Credits

- Font: [SF Pro Display](https://developer.apple.com/fonts/)
- Built for Rainmeter by [pitam-on-git](https://github.com/pitam-on-git)

---

## 📢 License

This project is open-source. Feel free to use, modify, and share!

---

> **Tip:** Experiment with different fonts and effects to match your desktop style!
