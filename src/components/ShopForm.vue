<template>
    <form @submit.prevent="submitForm" class="shop-form">
        <h3>Додати новий магазин</h3>

        <CustomInput v-model.capitalize="shop.name" label="Назва (авто-велика літера):" placeholder="Введіть назву" />

        <CustomInput v-model="shop.address" label="Адреса:" placeholder="Введіть адресу" />

        <CustomInput v-model.numberOnly="shop.phone" label="Телефон:" placeholder="Введіть телефон" mask="(XXX) XXX-XX-XX" maxlength="15І" />

        <div class="custom-select-group">
            <label>Спеціалізація:</label>
            <select v-model="shop.specialization" required>
                <option disabled value="">Оберіть спеціалізацію...</option>
                <option v-for="spec in availableSpecializations" :key="spec" :value="spec">
                    {{ spec }}
                </option>
            </select>
        </div>

        <CustomInput v-model.numberOnly="shop.hours" label="Час роботи:" placeholder="08:00 - 22:00" mask="XX:XX - XX:XX" maxlength="13" />

        <button type="submit">Зберегти магазин</button>
    </form>
</template>

<script>
import CustomInput from './CustomInput.vue';

export default {
    name: 'ShopForm',
    components: { CustomInput },
    data() {
        return {
            shop: {
                name: '',
                address: '',
                phone: '',
                specialization: '', 
                hours: ''
            },
            availableSpecializations: [
                'Продукти харчування',
                'Одяг та взуття',
                'Електроніка та побутова техніка',
                'Аптека',
                'Будівельні матеріали',
                'Побутова хімія',
                'Книги та канцелярія',
                'Інше'
            ]
        };
    },
    methods: {
        submitForm() {
            this.$emit('add-shop', { ...this.shop, id: Date.now() });

            this.shop = {
                name: '',
                address: '',
                phone: '',
                specialization: '',
                hours: ''
            };
        }
    }
}
</script>

<style scoped>
.shop-form {
    border: 1px solid #ccc;
    padding: 15px;
    border-radius: 8px;
    margin-bottom: 20px;
    background-color: #fff;
}

.custom-select-group {
    margin-bottom: 10px;
}

.custom-select-group label {
    display: block;
    margin-bottom: 5px;
    font-size: 14px;
}

.custom-select-group select {
    width: 100%;
    padding: 8px;
    box-sizing: border-box;
    border: 1px solid #ccc;
    border-radius: 4px;
}

button {
    padding: 10px 16px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    width: 100%;
    margin-top: 10px;
    font-weight: bold;
}

button:hover {
    background-color: #45a049;
}
</style>