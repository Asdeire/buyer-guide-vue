<template>
  <div class="app-container">
    <h1>Довідник покупця</h1>

    <div class="filters-box">
      <h3>Фільтрація підприємств</h3>
      <div class="filters-grid">
        <div class="filter-item">
          <label>Назва:</label>
          <input v-model="filters.name" placeholder="Назва магазину..." />
        </div>

        <div class="filter-item">
          <label>Адреса:</label>
          <input v-model="filters.address" placeholder="Вулиця, район..." />
        </div>

        <div class="filter-item">
          <label>Спеціалізація:</label>
          <select v-model="filters.specialization">
            <option value="">Усі спеціалізації</option>
            <option v-for="spec in uniqueSpecializations" :key="spec" :value="spec">
              {{ spec }}
            </option>
          </select>
        </div>
      </div>
      <button @click="resetFilters" class="reset-btn">Скинути фільтри</button>
    </div>

    <div class="main-content">
      <ShopForm @add-shop="handleAddShop" />

      <ShopList :shops="filteredShops" @remove-shop="handleRemoveShop" />
    </div>
  </div>
</template>

<script>
import ShopForm from './components/ShopForm.vue';
import ShopList from './components/ShopList.vue';

export default {
  name: 'App',
  components: { ShopForm, ShopList },
  data() {
    return {
      shops: [],
      filters: {
        name: '',
        address: '',
        specialization: ''
      }
    };
  },
  computed: {
    uniqueSpecializations() {
      const specs = this.shops.map(shop => shop.specialization).filter(Boolean);
      return [...new Set(specs)];
    },

    filteredShops() {
      return this.shops.filter(shop => {
        const matchName = shop.name.toLowerCase().includes(this.filters.name.toLowerCase());
        const matchAddress = shop.address.toLowerCase().includes(this.filters.address.toLowerCase());

        const matchSpecialization = this.filters.specialization === '' ||
          shop.specialization === this.filters.specialization;

        return matchName && matchAddress && matchSpecialization;
      });
    }
  },
  methods: {
    handleAddShop(newShop) {
      this.shops.push(newShop);
      this.saveToLocalStorage();
    },
    handleRemoveShop(id) {
      this.shops = this.shops.filter(shop => shop.id !== id);
      this.saveToLocalStorage();
    },
    resetFilters() {
      this.filters = { name: '', address: '', specialization: '' };
    },
    saveToLocalStorage() {
      localStorage.setItem('shops-data', JSON.stringify(this.shops));
    },
    loadFromLocalStorage() {
      const savedData = localStorage.getItem('shops-data');
      if (savedData) {
        this.shops = JSON.parse(savedData);
      }
    }
  },
  mounted() {
    this.loadFromLocalStorage();
  }
}
</script>

<style>
.app-container {
  font-family: Arial, sans-serif;
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
}

.filters-box {
  background: #f9f9f9;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
  border: 1px solid #ddd;
}

.filters-box h3 {
  margin-top: 0;
}

.filters-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-bottom: 15px;
}

.filter-item {
  display: flex;
  flex-direction: column;
}

.filter-item label {
  font-size: 14px;
  margin-bottom: 5px;
  font-weight: bold;
}

.filter-item input,
.filter-item select {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.reset-btn {
  background-color: #607d8b;
  color: white;
  border: none;
  padding: 8px 15px;
  border-radius: 4px;
  cursor: pointer;
}

.reset-btn:hover {
  background-color: #455a64;
}

.main-content {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 20px;
}

@media (max-width: 600px) {
  .main-content {
    grid-template-columns: 1fr;
  }
}
</style>