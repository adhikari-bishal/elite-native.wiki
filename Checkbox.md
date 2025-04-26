# Checkbox

The `Checkbox` is a custom form input component built with React Native and integrated with `react-hook-form`. It displays a checkbox along with a label and validation error messages.

## 📦 Props

| Prop Name         | Type     | Required | Default | Description                                    |
|-------------------|----------|----------|---------|------------------------------------------------|
| `control`         | `any`    | ✅ Yes    | —       | The control object from `react-hook-form`.     |
| `name`            | `string` | ✅ Yes    | —       | The name of the field for form control.        |
| `label`           | `string` | ✅ Yes    | —       | The text label displayed next to the checkbox. |
| `validationRules` | `object` | No       | `{}`    | Validation rules for the checkbox field.       |

## 🎨 Styling

- **Unchecked:** Shows an empty bordered box.
- **Checked:** Shows a check icon colored with `colors.primary`.
- **Label:** Changes font weight when checked.
- **Error Message:** Displays validation error below the checkbox if any.

## 🔗 Usage

```tsx
import { Checkbox } from 'elite-native';

<Checkbox
    control={control}
    name="agreeTerms"
    label="I agree to the Terms and Conditions"
    validationRules={{ required: "You must agree before continuing." }}
/>
```

## 🧪 Testing

- The check icon can be selected with `testID="checkbox-item-icon"` for unit or UI testing.
