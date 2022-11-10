# elSelect

## Basic Usage

```html
<FormKit type="form" value="data">
    <FormKit type="elSelect" label="select" name="input1" :options="cities">
</FormKit>
```

#### elSelect
Custom template
```html
<template>
  <FormKit type="elSelect" label="select (Custom template)" name="input1" :options="cities">
      <template #option="{ item }">
          <span style="float: left">{{ item.label }}</span>
          <span style="
              float: right;
              color: var(--el-text-color-secondary);
              font-size: 13px;
              ">{{ item.value }}
          </span>
      </template>
  </FormKit>
<template>
```