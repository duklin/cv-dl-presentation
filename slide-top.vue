<script setup>
import finki from './logos/finki.png'
import codechem from './logos/codechem.png'
// The day the deck is opened or exported. For a fixed date, use a string: '15 January 2027'
const date = new Date().toLocaleDateString('en-GB', { day: 'numeric', month: 'long', year: 'numeric' })
</script>

<template>
  <footer class="deck-footer">
    <span>{{ date }}</span>
    <img :src="finki" alt="FINKI">
    <img :src="codechem" alt="CodeChem">
  </footer>
</template>
