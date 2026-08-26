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

### Points clés

- **Pas de HTML/CSS** : en React Native, on n'utilise pas `<div>`/`<span>` mais des composants natifs comme `<View>` (conteneur, équivalent d'un `<div>`) et `<Text>` (tout texte affiché DOIT être dans un `<Text>`, contrairement au web).
- **Flexbox par défaut** : contrairement au web où `display: flex` doit être activé explicitement, en React Native **tout** conteneur (`<View>`) est flex par défaut, et la direction par défaut est `column` (et non `row` comme sur le web).
- **`flex: 1`** sur `container` : fait en sorte que la `View` occupe tout l'espace disponible de son parent (ici l'écran entier).
- **`alignItems` / `justifyContent`** : `alignItems` positionne sur l'axe secondaire (horizontal ici, puisque la direction est `column`), `justifyContent` sur l'axe principal (vertical).
- **`StyleSheet.create({...})`** : pas obligatoire (un simple objet JS fonctionnerait), mais recommandé — cela valide les styles et permet des optimisations de performance en interne par React Native.
- **Bug à noter** : `dummyText` déclare `padding: 16` deux fois (lignes dupliquées) — en JS, la deuxième déclaration écrase silencieusement la première sans erreur ; à corriger en gardant une seule occurrence.

## 3. Managing State (Adding & Rendering a List of Goals)

```jsx

import { useState } from "react";
import { Button, StyleSheet, Text, TextInput, View } from "react-native";
export default function App() {
  const [enteredGoalText, setEnteredGoalText] = useState("");
  const [courseGoals, setCourseGoals] = useState([]);
  function goalInputHandler(enteredText) {
    setEnteredGoalText(enteredText);
  }
  function addGoalHandler() {
    setCourseGoals((currentCourseGolas) => [
      ...currentCourseGolas,
      enteredGoalText,
    ]);
  }
  return (
    <View style={styles.appContainer}>
      <View style={styles.inputContainer}>
        <TextInput
          style={styles.textInput}
          placeholder="Your course goal"
          onChangeText={goalInputHandler}
        />
        <Button title="Add Goal" onPress={addGoalHandler} />
      </View>
      <View style={styles.goalContainer}>
        {courseGoals.map((goal) => (
          <View key={goal} style={styles.goalItem}>
            <Text style={styles.goalText}>{goal}</Text>
          </View>
        ))}
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  appContainer: {
    flex: 1,
    padding: 50,
    paddingHorizontal: 16,
  },
  inputContainer: {
    flex: 1,
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
    paddingBottom: 24,
    borderBottomWidth: 1,
    borderBottomColor: "#cccccc",
  },
  textInput: {
    borderWidth: 1,
    borderColor: "#6d3636",
    width: "80%",
    marginRight: 8,
    padding: 8,
  },
  goalContainer: {
    flex: 5,
  },
  goalItem: {
    margin: 8,
    padding: 8,
    borderRadius: 6,
    backgroundColor: "#5e0acc",
    color: "white",
  },
  goalText: {
    color: "white",
  },
});
```

### Points clés

- **`useState`** : hook React qui déclare une variable d'état (`enteredGoalText`, `courseGoals`) et sa fonction de mise à jour (`setEnteredGoalText`, `setCourseGoals`). Modifier l'état via ces fonctions déclenche un nouveau rendu du composant — modifier directement la variable ne ferait rien.
- **`onChangeText={goalInputHandler}`** sur `TextInput` : callback appelé à chaque frappe, avec le texte courant en paramètre ; c'est ce qui garde `enteredGoalText` synchronisé avec ce que l'utilisateur tape.
- **Mise à jour fonctionnelle de l'état** : `setCourseGoals((currentCourseGolas) => [...currentCourseGolas, enteredGoalText])` plutôt que `setCourseGoals([...courseGoals, enteredGoalText])`. Utiliser la forme avec fonction garantit qu'on part bien de la valeur d'état la plus récente, même si plusieurs mises à jour sont programmées à la suite (évite des bugs de state obsolète/"stale state").
- **Immutabilité** : on ne modifie jamais `courseGoals` directement (pas de `.push()`) ; on crée un **nouveau tableau** avec le spread `...currentCourseGolas` puis le nouvel élément. React détecte les changements en comparant les références, donc muter l'ancien tableau ne provoquerait pas de re-render.
- **`{courseGoals.map((goal) => ...)}`** : façon "manuelle" d'afficher une liste en JSX — fonctionne, mais rend tous les éléments d'un coup et nécessite une `key` unique par élément (ici le texte du goal lui-même, ce qui est fragile — voir section 4).
- **Limite de cette approche** : si deux objectifs ont exactement le même texte, la `key={goal}` n'est plus unique, ce que React signalera par un warning et qui peut provoquer un rendu incorrect ; c'est corrigé en section 4 en donnant un `id` à chaque objectif.

## 4. Rendering Lists Efficiently (FlatList)

`.map()` fonctionne, mais il rend **toute** la liste d'un coup, même les éléments hors écran. Pour des listes potentiellement longues, React Native fournit `FlatList`, qui ne rend que les éléments visibles à l'écran (+ un buffer) et les recycle au scroll — bien plus performant.

Autre problème corrigé ici : utiliser le texte du goal comme `key` (comme en section 3) casse dès que deux objectifs ont le même texte, car React a besoin d'une clé **unique** par élément. La solution est de générer un `id` unique à la création de chaque objectif.

```jsx
import { useState } from "react";
import {
  Button,
  FlatList,
  StyleSheet,
  Text,
  TextInput,
  View,
} from "react-native";
export default function App() {
  const [enteredGoalText, setEnteredGoalText] = useState("");
  const [courseGoals, setCourseGoals] = useState([]);
  function goalInputHandler(enteredText) {
    setEnteredGoalText(enteredText);
  }
  function addGoalHandler() {
    setCourseGoals((currentCourseGolas) => [
      ...currentCourseGolas,
      { text: enteredGoalText, id: Math.random().toString() },
    ]);
  }
  return (
    <View style={styles.appContainer}>
      <View style={styles.inputContainer}>
        <TextInput
          style={styles.textInput}
          placeholder="Your course goal"
          onChangeText={goalInputHandler}
        />
        <Button title="Add Goal" onPress={addGoalHandler} />
      </View>
      <View style={styles.goalContainer}>
        <FlatList
          data={courseGoals}
          renderItem={(itemData) => {
            return (
              <View style={styles.goalItem}>
                <Text style={styles.goalText}>{itemData.item.text}</Text>
              </View>
            );
          }}
          keyExtractor={(item, index) => {
            return item.id;
          }}
          alwaysBounceVertical={false}
        />
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  appContainer: {
    flex: 1,
    padding: 50,
    paddingHorizontal: 16,
  },
  inputContainer: {
    flex: 1,
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
    paddingBottom: 24,
    borderBottomWidth: 1,
    borderBottomColor: "#cccccc",
  },
  textInput: {
    borderWidth: 1,
    borderColor: "#6d3636",
    width: "80%",
    marginRight: 8,
    padding: 8,
  },
  goalContainer: {
    flex: 5,
  },
  goalItem: {
    margin: 8,
    padding: 8,
    borderRadius: 6,
    backgroundColor: "#5e0acc",
    color: "white",
  },
  goalText: {
    color: "white",
  },
});
```

### Points clés

- **`{ text, id }` au lieu d'une simple string** : chaque objectif est maintenant un objet. `id: Math.random().toString()` génère un identifiant unique lors de l'ajout, indépendant du contenu du texte (deux objectifs identiques restent distincts).
- **`<FlatList data={...} renderItem={...} keyExtractor={...} />`** remplace `{array.map(...)}` :
  - `data` : le tableau à afficher (`courseGoals`).
  - `renderItem` : fonction appelée pour chaque élément ; reçoit un objet dont `itemData.item` est l'élément courant (ici `{ text, id }`). On accède donc au texte via `itemData.item.text`.
  - `keyExtractor` : indique à `FlatList` comment obtenir une clé unique par élément (`item.id`), au lieu d'utiliser l'index ou le texte comme avec `map`/`key`.
- **`alwaysBounceVertical={false}`** (iOS) : désactive le rebond élastique quand on scroll au-delà du haut de la liste, même si le contenu ne remplit pas tout l'écran.
- **Pourquoi ne plus utiliser `<View>` autour de la liste avec `.map()`** : `FlatList` gère elle-même le scroll et le rendu virtualisé ; il ne faut pas la mettre dans un `ScrollView`, et son conteneur parent doit avoir une taille définie (ici via `flex: 5` sur `goalContainer`).
