# 📦 AlertModal

`AlertModal` is a customizable and reusable modal dialog component for React Native that displays an alert with a title, description, and action buttons.

---

## ✨ Features

- Fully customizable alert modal  
- Optional title and multiple action buttons  
- Can be dismissed by tapping outside (configurable)  
- Accepts custom styles for flexibility  

---

## 🚀 Usage

```tsx
import React, { useState } from "react";
import { Text } from "react-native";
import AlertModal from "your-package-name/components/AlertModal";

const ExampleScreen = () => {
  const [visible, setVisible] = useState(false);

  return (
    <>
      <Button title="Show Alert" onPress={() => setVisible(true)} />

      <AlertModal
        visible={visible}
        title="Delete Item"
        description="Are you sure you want to delete this item?"
        onClose={() => setVisible(false)}
        actions={[
          {
            child: <Text style={{ color: "#fff" }}>Cancel</Text>,
            onPress: () => setVisible(false),
          },
          {
            child: <Text style={{ color: "#fff" }}>Confirm</Text>,
            onPress: () => {
              // handle delete
              setVisible(false);
            },
          },
        ]}
      />
    </>
  );
};
```

---

## 🧩 Props

| Prop                    | Type                   | Default     | Description                                      |
|-------------------------|------------------------|-------------|--------------------------------------------------|
| `visible`               | `boolean`              | `required`  | Controls modal visibility                        |
| `dismissable`           | `boolean`              | `true`      | If true, tapping outside the modal will close it |
| `title`                 | `string`               | `"Alert"`   | Title of the modal                               |
| `description`           | `string`               | `required`  | Description text                                 |
| `onClose`               | `() => void`           | `required`  | Callback for closing the modal                   |
| `actions`               | `Action[]`             | `[]`        | Array of action buttons to render                |
| `containerStyle`        | `StyleProp<ViewStyle>` | `undefined` | Custom style for the modal container             |
| `actionsContainerStyle` | `StyleProp<ViewStyle>` | `undefined` | Custom style for the actions container           |

---

## 🛠️ Action Object

Each item in the `actions` array should be an object of type:

```ts
interface Action {
  child: React.ReactNode;
  onPress: () => void;
  style?: StyleProp<ViewStyle>;
}
```

---

## 🧪 Example Action

```tsx
{
  child: <Text style={{ color: "#fff" }}>Confirm</Text>,
  onPress: () => console.log("Confirmed!"),
  style: { backgroundColor: "green" }
}
```

---

## 🎨 Styling

The modal includes default styling, but you can override:

- `containerStyle` for the modal box  
- `actionsContainerStyle` for the button row  
- `style` on individual action buttons  

---

## 📎 Dependencies

- React Native Modal  
- TouchableOpacity / Pressable for interactions  
- Typescript for type safety  
