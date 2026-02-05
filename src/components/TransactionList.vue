<template>
  <h3>History</h3>
  <ul id="list" class="list">
    <li
      v-for="transaction in transactions"
      :key="transaction.id"
      :class="transaction.amount < 0 ? 'minus' : 'plus'"
    >
      {{ transaction.text }}
      <span>${{ transaction.amount }}</span
      ><button @click="deleteTransaction(transaction.id)" class="delete-btn">
        x
      </button>
    </li>
  </ul>
</template>

<script setup>
//   data() {
//     return {
//       transactions: [
//         { if: 1, text: "Flower", amount: -19.99 },
//         { id: 2, text: "Salary", amount: 398.44 },
//         { id: 3, text: "Book", amount: -9.99 },
//         { id: 4, text: "Camera", amount: -89.99 },
//       ],
//     };
//   },

import { defineProps } from "vue";
const emit = defineEmits(["transactionDeleted"]);
const props = defineProps({
  transactions: {
    type: Array,
    required: true,
  },
});
const deleteTransaction = (id) => {
  emit("transactionDeleted", id);
};
</script>

<style></style>
