A customizable checkbox group component for React Native forms using `react-hook-form`. It supports horizontal and vertical layouts, alignment customization, and validation support.

---

## 📦 Props

| Prop                    | Type                                                                                  | Required | Description                                                              |
|-------------------------|---------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------|
| `control`               | `any`                                                                                 | ✅        | The control object from `react-hook-form`.                               |
| `name`                  | `string`                                                                              | ✅        | The name of the form field.                                              |
| `label`                 | `string`                                                                              | ✅        | The label for the checkbox group.                                        |
| `validationRules`       | `object`                                                                              | ❌        | Validation rules for the field.                                          |
| `options`               | `CheckboxOption[]`                                                                    | ✅        | List of checkbox options.                                                |
| `optionsHorizontal`     | `boolean`                                                                             | ❌        | Layout direction. `true` for horizontal, `false` for vertical (default). |
| `containerStyle`        | `StyleProp<ViewStyle>`                                                                | ❌        | Style for the outer container.                                           |
| `labelStyle`            | `StyleProp<TextStyle>`                                                                | ❌        | Style for the main label.                                                |
| `checkboxLabelStyle`    | `StyleProp<TextStyle>`                                                                | ❌        | Style for individual checkbox labels.                                    |
| `optionsContainerStyle` | `StyleProp<ViewStyle>`                                                                | ❌        | Style for the container of checkbox items.                               |
| `optionsAlignment`      | `"flex-start"` \| `"center"` \| `"flex-end"` \| `"space-between"` \| `"space-around"` | ❌        | Align the checkbox options inside the container. Default: `"flex-start"` |

---

## 🧱 CheckboxOption Interface

```ts
export interface CheckboxOption {
  label: string;
  value: string;
  disabled?: boolean;
}
```

---

## ✅ Example Usage

```tsx
<CheckboxGroup
  control={control}
  name="hobbies"
  label="Select Hobbies"
  options={[
    { label: "Music", value: "music" },
    { label: "Travel", value: "travel" },
    { label: "Reading", value: "reading", disabled: true },
  ]}
  optionsHorizontal={true}
  optionsAlignment="center"
  labelStyle={{ fontSize: 14, fontWeight: "bold" }}
  checkboxLabelStyle={{ fontSize: 12 }}
  optionsContainerStyle={{ marginTop: 8 }}
/>
```

---

## 📐 Layout and Styling

- Use `optionsHorizontal` to control the layout direction.
- `optionsAlignment` allows flex alignment inside the options container (`justifyContent`).

---

## 🚫 Validation & Errors

- Supports validation via `react-hook-form`'s `rules`.
- Displays validation error messages under the group if any rule fails.
