# Toggle Switch

A reusable `ToggleSwitch` component for React Native applications that integrates with react-hook-form for form management.

## Overview

The ToggleSwitch component provides a customizable toggle interface with the following features:

* Form integration via react-hook-form
* Customizable colors and styling
* Error handling and validation
* Type safety with TypeScript
* Accessibility support

## Usage

```tsx
import { useForm } from 'react-hook-form';
import { ToggleSwitch } from 'elite-native';

function MyForm() {
  const form = useForm({
    defaultValues: {
      notifications: false
    }
  });

  return (
    <ToggleSwitch
      control={form.control}
      name="notifications"
      label="Enable Notifications"
      onColor="#4CAF50"
      thumbColor="#fff"
      trackColor={{
        false: '#767577',
        true: '#4CAF50'
      }}
      validationRules={{
        required: 'Notifications setting is required'
      }}
    />
  );
}
```

## Props

| Prop              | Type    | Required | Default                                        | Description                           |
|-------------------|---------|----------|------------------------------------------------|---------------------------------------|
| `control`         | Object  | ✓        | -                                              | react-hook-form control object        |
| `name`            | string  | ✓        | -                                              | Form field name                       |
| `label`           | string  | ✗        | -                                              | Label displayed above the switch      |
| `validationRules` | Object  | ✗        | {}                                             | Validation rules for react-hook-form  |
| `onColor`         | string  | ✗        | colors.primary                                 | Color when switch is on               |
| `thumbColor`      | string  | ✗        | colors.white                                   | Color of the switch thumb             |
| `trackColor`      | Object  | ✗        | {false: colors.disabled, true: colors.primary} | Colors for the track in off/on states |
| `disabled`        | boolean | ✗        | false                                          | Disable the switch                    |

## Features

### Form Integration

The component integrates seamlessly with react-hook-form for form management:
```tsx
const form = useForm({
  defaultValues: {
    toggleValue: false
  }
});
```

### Customization

The component supports extensive customization through props:
```tsx
<ToggleSwitch
  onColor="#4CAF50"                    // Green when on
  thumbColor="#fff"                    // White thumb
  trackColor={{
    false: '#767577',                 // Gray when off
    true: '#4CAF50'                    // Green when on
  }}
/>
```

### Error Handling

The component handles validation errors through react-hook-form:
```tsx
validationRules={{
  required: 'This field is required',
  validate: {
    isTrue: (value) => value || 'Must be enabled'
  }
}}
```