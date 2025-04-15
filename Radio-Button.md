# RadioButton

A customizable radio button component for React Native with integrated `react-hook-form` support. Allows vertical or horizontal layout, error display, and custom styling.

## Props

| Prop                  | Type               | Default Value     | Description                                                                 |
|-----------------------|--------------------|-------------------|-----------------------------------------------------------------------------|
| `control`             | `any`              | –                 | The control object from `react-hook-form`.                                  |
| `name`                | `string`           | –                 | The field name used by `react-hook-form`.                                   |
| `label`               | `string?`          | –                 | Optional label to display above the radio buttons.                          |
| `labelStyle`          | `TextStyle?`       | –                 | Custom style for the label text.                                            |
| `options`             | `Option[]`         | –                 | Array of options (`{ label: string; value: string }`).                      |
| `optionsHorizontal`   | `boolean?`         | `false`           | If `true`, lays out options horizontally.                                   |
| `optionSelectedColor` | `string?`          | `colors.primary`  | Color of the inner circle when selected.                                    |
| `validationRules`     | `object?`          | –                 | Validation rules passed to `react-hook-form`.                               |

## Usage

### Basic Example

```tsx
import { useForm } from "react-hook-form";
import { RadioButton } from "elite-native";

const options = [
  { label: "Option A", value: "a" },
  { label: "Option B", value: "b" },
];

const App = () => {
  const { control, handleSubmit } = useForm();

  const onSubmit = (data) => {
    console.log(data);
  };

  return (
    <RadioButton
      control={control}
      name="selection"
      label="Choose an option"
      options={options}
      optionsHorizontal={true}
      optionSelectedColor="blue"
    />
  );
};
```

### With Validation (Required)

```tsx
const { control, handleSubmit } = useForm();

return (
  <RadioButton
    control={control}
    name="choice"
    label="Pick one option"
    options={[
      { label: "Yes", value: "yes" },
      { label: "No", value: "no" },
    ]}
    validationRules={{
      required: "This field is required",
    }}
  />
);
```

### Showing Error Messages

The component automatically displays validation errors from `react-hook-form` if the field is invalid and has an error message:

```tsx
validationRules={{
  required: "Please make a selection",
}}
```

This message will appear below the radio button when the user tries to submit without selecting an option.

## Styling

The RadioButton component comes with default styles and supports the following customizations:

- `labelStyle`: Apply custom styles to the label text.
- `optionSelectedColor`: Change the active radio button color.
- `optionsHorizontal`: Toggle layout between vertical and horizontal.

## Dependencies

- [`react-hook-form`](https://react-hook-form.com/) for form control.
- Built-in `TouchableOpacity`, `Text`, `View`, and `StyleSheet` from `react-native`.
