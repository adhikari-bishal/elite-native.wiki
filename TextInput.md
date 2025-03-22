```js
import React from "react";
import { View, Button } from "react-native";
import { TextInput } from "elite-native";
import { useForm } from "react-hook-form";

const App = () => {
    const { control, handleSubmit } = useForm();

    const onSubmit = (data) => {
        alert(`Submitted! Name: ${data.name}`);
    };

    return (
        <View>
            <TextInput control={control} label="Name" name="name" placeholder="Enter your name" />
            
            <Button title="Submit" onPress={handleSubmit(onSubmit)} />
        </View>
    );
};

export default App;
```