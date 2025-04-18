# 📄 `TextInput` Component

A reusable, styled input field component integrated with `react-hook-form`, with support for validation, label display, error handling, and custom left/right content.

---

## 🔧 Props

| Prop             | Type               | Required | Description                                                                  |
|------------------|--------------------|----------|------------------------------------------------------------------------------|
| `control`        | `any`              | ✅        | The `control` object from `react-hook-form`.                                 |
| `name`           | `string`           | ✅        | Name of the field, used as the form key.                                     |
| `label`          | `string`           | ❌        | Optional label displayed above the input field.                              |
| `placeholder`    | `string`           | ❌        | Placeholder text shown in the input.                                         |
| `validationRules`| `object`           | ❌        | Validation rules compatible with `react-hook-form`.                          |
| `errorMessage`   | `string`           | ❌        | Default error message shown if validation fails.                             |
| `errorColor`     | `string`           | ❌        | Color used for the error message and border (`default: colors.danger`).      |
| `style`          | `ViewStyle`        | ❌        | Custom styles for the input container.                                       |
| `leftContent`    | `React.ReactNode`  | ❌        | Optional content rendered on the left inside the input container.            |
| `rightContent`   | `React.ReactNode`  | ❌        | Optional content rendered on the right inside the input container.           |

---

## 🧠 Usage

```tsx
import { useForm } from 'react-hook-form';
import TextInput from './components/TextInput';

export default function LoginForm() {
  const { control, handleSubmit } = useForm();

  const onSubmit = (data: any) => {
    console.log(data);
  };

  return (
    <TextInput
      control={control}
      name="email"
      label="Email Address"
      placeholder="Enter your email"
      validationRules={{ required: 'Email is required' }}
    />
  );
}
```

---

## 🎨 Styles

You can pass additional styles to the input container using the `style` prop.

```tsx
<TextInput
  control={control}
  name="username"
  label="Username"
  style={{ borderColor: 'blue' }}
/>
```

---

## ❗ Error Handling

Errors are displayed below the input if validation fails. You can customize the error color and message:

```tsx
<TextInput
  control={control}
  name="password"
  label="Password"
  validationRules={{ required: true }}
  errorMessage="Please enter your password"
  errorColor="#FF0000"
/>
```

---

## 🧩 Left/Right Content

You can add icons or any React node to the left or right side of the input.

```tsx
<TextInput
  control={control}
  name="search"
  placeholder="Search"
  leftContent={<Icon name="search" />}
  rightContent={<Icon name="clear" onPress={clearInput} />}
/>
```

---

## 📁 File Location

`components/TextInput.tsx`

---

## 📦 Dependencies

- `react`
- `react-native`
- `react-hook-form`
- `prop-types`

---
