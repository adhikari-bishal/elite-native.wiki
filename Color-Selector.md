# ColorSelector Component

The `ColorSelector` component is a customizable color picker built with React Native. It allows users to select a color from a predefined list and optionally shows a selected icon.

## Props

| Prop             | Type                      | Default      | Description                                  |
|------------------|---------------------------|--------------|----------------------------------------------|
| `colors`         | `ColorValue[]`            | **Required** | Array of colors to display.                  |
| `onColorSelect`  | `(color: string) => void` | `() => {}`   | Callback triggered when a color is selected. |
| `defaultColor`   | `string`                  | `colors[0]`  | The initially selected color.                |
| `selectedIcon`   | `React.ReactNode`         | `undefined`  | Icon to show on the selected color.          |
| `containerStyle` | `StyleProp<ViewStyle>`    | -            | Style for the container.                     |
| `itemStyle`      | `StyleProp<ViewStyle>`    | -            | Style for each color circle.                 |

## Usage

```tsx
import React from "react";
import { View, Text } from "react-native";
import {ColorSelector} from "elite-native";
import { MaterialIcons } from "@expo/vector-icons";

export default function App() {
    const handleColorChange = (color: string) => {
        console.log("Selected color:", color);
    };

    return (
        <View style={{ padding: 20 }}>
            <Text>Select a Color:</Text>
            <ColorSelector
                colors={["#FF0000", "#00FF00", "#0000FF"]}
                defaultColor="#00FF00"
                onColorSelect={handleColorChange}
                selectedIcon={<MaterialIcons name="check" size={20} color="#fff" />}
            />
        </View>
    );
}
```

## Styling

The `ColorSelector` uses basic styling with rounded color circles. You can customize the container and individual circle styles using the `containerStyle` and `itemStyle` props.
