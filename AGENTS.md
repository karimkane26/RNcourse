# Expo HAS CHANGED

> Note : lire la documentation versionnée exacte sur https://docs.expo.dev/versions/v57.0.0/ avant d'écrire du code.

## 1. Installation

_(à compléter)_

## 2. Exploring Layouts & FlexBox

```jsx
import { Button, StyleSheet, Text, View } from "react-native";

export default function App() {
  return (
    <View style={styles.container}>
      <View style={styles.dummyText}>
        <Text>Another piece</Text>
      </View>
      <Text style={styles.dummyText}>Hello World!!!!</Text>
      <Button title="Tap me" />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
  },
  dummyText: {
    margin: 16,
    padding: 16,
    padding: 16,
    borderWidth: 2,
    borderColor: "blue",
  },
});
```
