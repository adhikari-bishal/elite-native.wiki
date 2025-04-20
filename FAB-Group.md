# FAB Group

A pill-shaped Floating Action Button (FAB) group for React Native with multiple clickable actions, each with an icon and optional label.

---

## ✨ Features

- Displays multiple FAB actions in a row inside a single rounded container
- Each action has its own `onPress` handler
- Optional label below each icon
- Customizable position: left, center, or right
- Supports theming via props

---

## 🚀 Usage

```tsx
import { FABGroup } from 'elite-native';

<FABGroup
  actions={[
    { icon: <AddIcon />, label: "Add", onPress: () => console.log("Add") },
    { icon: <EditIcon />, label: "Edit", onPress: () => console.log("Edit") },
    { icon: <DeleteIcon />, label: "Delete", onPress: () => console.log("Delete") },
  ]}
  position="center"
/>
```

---

## 🔧 Props

| Prop             | Type                            | Default      | Description                                                        |
|------------------|---------------------------------|--------------|--------------------------------------------------------------------|
| `actions`        | `FABAction[]`                   | **required** | Array of actions to show. Each has `icon`, `label`, and `onPress`. |
| `position`       | `"left" \| "center" \| "right"` | `"center"`   | Horizontal positioning on the screen                               |
| `containerStyle` | `ViewStyle`                     | `undefined`  | Additional styling for the FAB group container                     |

### `FABAction`

```ts
interface FABAction {
  icon: React.ReactNode;
  label?: string;
  onPress: () => void;
}
```

---

## 💡 Notes

- Works well with vector icons like `react-native-vector-icons` or custom SVGs.
- Use fewer than 5 actions to maintain good spacing.
