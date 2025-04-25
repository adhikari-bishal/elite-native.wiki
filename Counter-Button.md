# Counter Button

The `CounterButton` is a reusable React Native component that provides increment and decrement functionality with a stylized UI. It can be used to change numeric values within a specified range and supports customization via props.

---

## ✅ Features

- Increment / Decrement buttons
- Min and Max limit support
- Disabled state handling
- Fully customizable styles

---

## 🚀 Usage

```tsx
import { CounterButton } from 'elite-native';

<CounterButton
  value={count}
  onIncrement={() => setCount(prev => prev + 1)}
  onDecrement={() => setCount(prev => prev - 1)}
  min={0}
  max={10}
/>
```

---

## 🔧 Props

| Prop              | Type                   | Default    | Description                            |
|-------------------|------------------------|------------|----------------------------------------|
| `value`           | `number`               | —          | The current value displayed.           |
| `onIncrement`     | `() => void`           | —          | Callback when incrementing.            |
| `onDecrement`     | `() => void`           | —          | Callback when decrementing.            |
| `min`             | `number`               | `0`        | Minimum allowed value.                 |
| `max`             | `number`               | `Infinity` | Maximum allowed value.                 |
| `disabled`        | `boolean`              | `false`    | Disables the entire counter.           |
| `containerStyle`  | `StyleProp<ViewStyle>` | —          | Custom style for the container.        |
| `buttonStyle`     | `StyleProp<ViewStyle>` | —          | Custom style for the buttons.          |
| `buttonIconStyle` | `StyleProp<TextStyle>` | —          | Custom style for the plus/minus icons. |
| `valueStyle`      | `StyleProp<TextStyle>` | —          | Custom style for the displayed value.  |

---

## 🎨 Styling

All parts of the component can be styled via props:
- `containerStyle`
- `buttonStyle`
- `buttonIconStyle`
- `valueStyle`

Example:
```tsx
<CounterButton
  value={5}
  onIncrement={() => {}}
  onDecrement={() => {}}
  containerStyle={{ backgroundColor: 'white' }}
  valueStyle={{ fontSize: 20, color: 'green' }}
/>
```

---

## 📌 Notes

- The width of the component adjusts based on the length of the `value`.
- The button icons (`+` and `-`) are styled using the default or provided `buttonIconStyle`.
