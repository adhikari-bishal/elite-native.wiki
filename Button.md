# Button

A customizable button component for React Native that supports text, icons, loading state, and various style options.

## Props

| Prop              | Type         | Default Value    | Description                                                                               |
|-------------------|--------------|------------------|-------------------------------------------------------------------------------------------|
| `label`           | `string`     | \-               | The label to display on the button.                                                       |
| `onPress`         | `function`   | \-               | Function to call when the button is pressed.                                              |
| `backgroundColor` | `string?`    | `colors.primary` | Background color of the button.                                                           |
| `textColor`       | `string?`    | `colors.white`   | Color of the button text.                                                                 |
| `marginTop`       | `number?`    | `10`             | Top margin of the button.                                                                 |
| `marginBottom`    | `number?`    | `10`             | Bottom margin of the button.                                                              |
| `uppercase`       | `boolean?`   | `false`          | If `true`, the button text will be capitalized.                                           |
| `loading`         | `boolean?`   | `false`          | If `true`, an activity indicator is shown in place of the button text.                    |
| `buttonStyle`     | `ViewStyle?` | \-               | Custom styles for the button container.                                                   |
| `textStyle`       | `TextStyle?` | \-               | Custom styles for the button text.                                                        |
| `leftIcon`        | `string?`    | \-               | The name of the icon to display on the left side of the button (MaterialCommunityIcons).  |
| `rightIcon`       | `string?`    | \-               | The name of the icon to display on the right side of the button (MaterialCommunityIcons). |
| `iconStyle`       | `object?`    | \-               | Custom styles for the icons.                                                              |

## Usage
```jsx
import {Button} from 'elite-native';

const App = () => {
    const handlePress = () => {
        console.log('Button Pressed');
    };

    return (
        <Button
            label="Submit"
            leftIcon="check-circle"
            rightIcon="arrow-right"
            onPress={handlePress}
            backgroundColor="green"
            textColor="white"
            uppercase={true}
            loading={false}
        />
    );
};

export default App;

```

## Example with Loading State
```jsx
<Button
    label="Submitting..."
    onPress={handlePress}
    loading={true}
    backgroundColor="blue"
    textColor="white"
/>
```

## Styling
The Button component has default styling that can be customized through the following props:

- `buttonStyle`: Customize the button container (e.g., padding, margin, border radius).
- `textStyle`: Customize the button text (e.g., font size, weight).
- `iconStyle`: Customize the icon (e.g., size, margin).

## Dependencies
- `react-native-vector-icons` for icon support. Ensure you have this package installed in your project.
