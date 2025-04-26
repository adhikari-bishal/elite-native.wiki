# Full Screen Loader

The `FullScreenLoader` is a full-screen loading indicator component built with React Native. It displays a centered spinner and can be customized for size and colors.

## 📦 Props

| Prop Name         | Type                   | Required | Default          | Description                            |
|-------------------|------------------------|----------|------------------|----------------------------------------|
| `size`            | `"small"` \| `"large"` | No       | `"large"`        | Size of the loading spinner.           |
| `backgroundColor` | `string`               | No       | `colors.white`   | Background color of the loader screen. |
| `iconColor`       | `string`               | No       | `colors.primary` | Color of the spinner icon.             |

## 🎨 Styling

- The loader takes full screen using `flex: 1`, and centers the spinner both vertically and horizontally.
- Background color is dynamically adjustable via the `backgroundColor` prop.

## 🔗 Example Usage

```tsx
import { FullScreenLoader } from "elite-native";

<FullScreenLoader
    size="large"
    backgroundColor="#f5f5f5"
    iconColor="#3498db"
/>
```
## 🧪 Testing

You can easily test this component by verifying the presence of `ActivityIndicator` and checking the props.
