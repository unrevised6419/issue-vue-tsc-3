<script setup lang="ts">
import LocalScope from './LocalScope.vue';
</script>

<template>
  <LocalScope #default="{ foo, bar }" :foo="42" bar="baz">
    {{ foo }} {{ bar }}
  </LocalScope>
</template>
