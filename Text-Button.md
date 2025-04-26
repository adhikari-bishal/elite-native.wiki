# Text Button

The `TextButton` is a customizable, reusable button component built with React Native that displays a text label and handles press events.

## 📦 Props

| Prop Name      | Type         | Required | Default        | Description                                      |
|----------------|--------------|----------|----------------|--------------------------------------------------|
| `label`        | `string`     | ✅ Yes    | —              | The text to be displayed inside the button.      |
| `onPress`      | `() => void` | ✅ Yes    | —              | Function to call when the button is pressed.     |
| `theme`        | `string`     | No       | `colors.black` | Text color of the label.                         |
| `marginTop`    | `number`     | No       | `10`           | Top margin for the button.                       |
| `marginBottom` | `number`     | No       | `10`           | Bottom margin for the button.                    |
| `alignSelf`    | `string`     | No       | `"left"`       | Text alignment inside the button.                |
| `fontSize`     | `number`     | No       | `15`           | Font size of the label text.                     |
| `fontWeight`   | `string`     | No       | `"400"`        | Font weight of the label text.                   |
| `uppercase`    | `boolean`    | No       | `false`        | If true, transforms the label text to uppercase. |

> 💡 This component also supports all `TouchableOpacityProps`.

## 🎨 Styling

This component uses the `StyleSheet` API to apply margins and text styles dynamically based on the props provided.

## 🔗 Example Usage

```tsx
import { TextButton } from "elite-native";

<TextButton
    label="Click Me"
    onPress={() => console.log("Pressed!")}
    theme="blue"
    marginTop={20}
    fontSize={18}
    fontWeight="bold"
    alignSelf="center"
    uppercase
/>
```

## 🧪 Testing

The `TouchableOpacity` has a `testID="button"` which can be used for testing.