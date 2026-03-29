<script setup>
import { ref, computed, onMounted } from 'vue';

const transactions = ref([]);
const title = ref('');
const amount = ref(null);
const type = ref('Income');
const filterType = ref('All');

// 👉 Edit index
const editIndex = ref(null);

onMounted(() => {
  const savedTransactions = localStorage.getItem('transactions');
  if (savedTransactions) {
    transactions.value = JSON.parse(savedTransactions);
  }
});

function resetForm(){
  title.value = '';
  amount.value = null;
  type.value = 'Income';
  editIndex.value = null;
}

// 👉 Add + Update
const handleSubmit = () => {
  if (amount.value <= 0) return alert('Amount must be greater than zero.');

  const transaction = { 
    title: title.value, 
    amount: amount.value, 
    type: type.value 
  };

  if (editIndex.value !== null) {
    // UPDATE
    transactions.value[editIndex.value] = transaction;
  } else {
    // ADD
    transactions.value.push(transaction);
  }

  localStorage.setItem('transactions', JSON.stringify(transactions.value));
  resetForm();
};

// 👉 Edit
const editTransaction = (index) => {
  const t = transactions.value[index];
  title.value = t.title;
  amount.value = t.amount;
  type.value = t.type;

  editIndex.value = index;
};

// 👉 Delete
const deleteTransaction = (index) => {
  transactions.value.splice(index, 1);
  localStorage.setItem('transactions', JSON.stringify(transactions.value));
};

const filteredTransactions = computed(() => {
  if (filterType.value === 'All') return transactions.value;
  return transactions.value.filter(t => t.type === filterType.value);
});

const totalIncome = computed(() => {
  return transactions.value
    .filter(t => t.type === 'Income')
    .reduce((sum, t) => sum + t.amount, 0);
});

const totalExpense = computed(() => {
  return transactions.value
    .filter(t => t.type === 'Expense')
    .reduce((sum, t) => sum + t.amount, 0);
});
</script>

<template>
  <div class="container mt-4">
    <h2 class="text-center">Expense Tracker</h2>
    
    <!-- Form -->
    <form @submit.prevent="handleSubmit" class="mb-4">
      <div class="mb-2">
        <input v-model="title" type="text" class="form-control" placeholder="Title" required />
      </div>
      <div class="mb-2">
        <input v-model.number="amount" type="number" class="form-control" placeholder="Amount" required min="1" />
      </div>
      <div class="mb-2">
        <select v-model="type" class="form-select">
          <option value="Income">Income</option>
          <option value="Expense">Expense</option>
        </select>
      </div>

      <!-- Dynamic Button -->
      <button type="submit" class="btn btn-primary w-100">
        {{ editIndex !== null ? 'Update Transaction' : 'Add Transaction' }}
      </button>
    </form>

    <!-- Summary -->
    <div class="mb-3 text-center">
      <h4>Total Income: tk {{ totalIncome }}</h4>
      <h4>Total Expense: tk {{ totalExpense }}</h4>
      <h4>Balance: tk {{ totalIncome - totalExpense }}</h4>
    </div>

    <!-- Filter -->
    <div class="mb-2">
      <button @click="filterType = 'All'" class="btn btn-secondary me-2">All</button>
      <button @click="filterType = 'Income'" class="btn btn-success me-2">Income</button>
      <button @click="filterType = 'Expense'" class="btn btn-danger">Expense</button>
    </div>

    <!-- Table -->
    <table class="table table-bordered">
      <thead>
        <tr>
          <th>Title</th>
          <th>Amount</th>
          <th>Type</th>
          <th>Action</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="(transaction, index) in filteredTransactions" :key="index">
          <td>{{ transaction.title }}</td>

          <td 
            :class="{
              'text-success': transaction.type === 'Income',
              'text-danger fw-bold': transaction.type === 'Expense' && transaction.amount >= 500
            }"
          >
            tk {{ transaction.amount }}
          </td>

          <td class="text-uppercase">{{ transaction.type }}</td>

          <td>
            <button @click="editTransaction(index)" class="btn btn-warning btn-sm me-2">
              Edit
            </button>
            <button @click="deleteTransaction(index)" class="btn btn-danger btn-sm">
              Delete
            </button>
          </td>
        </tr>

        <tr v-if="filteredTransactions.length === 0">
          <td colspan="4" class="text-center">No transactions recorded yet.</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style>
.container {
  max-width: 600px;
}
</style>