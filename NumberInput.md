```jsx
import React from "react";
import {Button, View} from "react-native";
import {NumberInput} from "elite-native";
import {useForm} from "react-hook-form";

const App = () => {
    const {control, handleSubmit} = useForm();

    const onSubmit = (data) => {
        alert(`Submitted! Age: ${data.age}`);
    };

    return (
        <View>
            <NumberInput control={control} label="Age" name="age" placeholder="Enter your age"/>

            <Button title="Submit" onPress={handleSubmit(onSubmit)}/>
        </View>
    );
};

export default App;
```