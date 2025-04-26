# Date Picker

A reusable `DatePicker` component for React Native applications that integrates with react-hook-form for form management.

## Overview

The `DatePicker` component provides a modal-based date selection interface with the following features:

* Form integration via react-hook-form
* Modal dialog for date selection
* Error handling and validation
* Customizable styling
* Type safety with TypeScript

## Props

| Prop              | Type   | Required | Default | Description                          |
|-------------------|--------|----------|---------|--------------------------------------|
| `control`         | Object | ✓        | -       | react-hook-form control object       |
| `name`            | string | ✓        | -       | Form field name                      |
| `label`           | string | ✓        | -       | Label displayed above the input      |
| `validationRules` | Object | ✗        | {}      | Validation rules for react-hook-form |

## Usage

```tsx
import { useForm } from 'react-hook-form';
import { DatePicker } from 'elite-native';

function MyForm() {
  const form = useForm({
    defaultValues: {
      birthDate: undefined
    }
  });

  return (
    <DatePicker
      control={form.control}
      name="birthDate"
      label="Birth Date"
      validationRules={{
        required: 'Birth date is required'
      }}
    />
  );
}
```

## Features

### Date Selection

* Displays current date by default
* Modal dialog with scrollable list of days (1-31)
* Formats selected date as YYYY-MM-DD
* Maintains state internally until confirmed

### Error Handling

* Shows error messages below the input
* Highlights border when invalid
* Customizable error colors via theme

## Implementation Details

### Modal Interface

The component uses React Native's built-in Modal component with custom styling:

```jsx
<Modal transparent={true} animationType="slide">
  <View style={styles.modalBackground}>
    <ScrollView>
      {/* Day selection options */}
    </ScrollView>
    <TouchableOpacity onPress={handleConfirm}>
      <Text>Confirm</Text>
    </TouchableOpacity>
  </View>
</Modal>
```

## Customization

The component accepts custom validation rules through the
prop:

```tsx
const validationRules = {
  required: 'Birth date is required',
  validate: {
    isFutureDate: (value) => value <= new Date() || 'Date must not be in the future'
  }
};
```