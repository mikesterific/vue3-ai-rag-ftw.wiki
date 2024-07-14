# Select Component

The Select component is a customizable dropdown selector built with Vue.js. It provides a user-friendly interface for selecting options from a predefined list, with built-in features such as local storage persistence and form validation.

## Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| modelValue | `String \| Number \| Boolean` | Yes | - | The selected value (v-model) |
| label | `String` | Yes | - | Label for the select input |
| options | `Array<{ label: string, value: string \| number }>` | Yes | - | Array of options for the select input |
| disabled | `Boolean` | No | `false` | Whether the select input is disabled |

## Usage

```vue
<template>
  <Select
    v-model="selectedValue"
    label="Choose an option"
    :options="[
      { label: 'Option 1', value: 1 },
      { label: 'Option 2', value: 2 },
      { label: 'Option 3', value: 3 }
    ]"
  />
</template>

<script>
import Select from './path/to/Select.vue';

export default {
  components: { Select },
  data() {
    return {
      selectedValue: null
    };
  }
};
</script>
```

## Features

1. **Local Storage Persistence**: The component automatically saves the selected value to localStorage, allowing it to persist across page reloads.

2. **Form Validation**: The `validate()` method can be called to check if a value has been selected. If not, it displays a validation message.

3. **Customizable Label**: The component allows for a custom label, which is displayed next to the select input.

4. **Disabled State**: The select input can be disabled by passing the `disabled` prop.

5. **Slot for Label Link**: There's a named slot `label-link` that can be used to add additional content next to the label.

## Styling

The component comes with some basic styling:
- The select input and label are displayed in a row layout.
- The label is bold and has a right margin.
- The select input has a full width, padding, and a border radius for a modern look.

You can further customize the styling by modifying the scoped styles in the component.

## Notes

- The component uses the `v-model` directive for two-way data binding.
- It emits an `update:modelValue` event when the selected value changes.
- The component is built using the Composition API with `defineComponent`.
- TypeScript is used for improved type checking and developer experience.

Remember to import and register this component in your Vue application before using it.