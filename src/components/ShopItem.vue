<template>
    <div class="shop-item">
        <h4>{{ shop.name }}</h4>
        <p><strong>Спеціалізація:</strong> {{ shop.specialization }}</p>
        <p><strong>Адреса:</strong> {{ shop.address }}</p>
        <p><strong>Телефон:</strong> {{ shop.phone }}</p>
        <p><strong>Час роботи:</strong> {{ shop.hours }}</p>

        <button @click="$emit('remove-shop', shop.id)" class="delete-btn">Видалити</button>
    </div>
</template>

<script>
export default {
    name: 'ShopItem',
    props: {
        shop: {
            type: Object,
            required: true
        }
    }
}
</script>

<style scoped>
.shop-item {
    border: 1px solid #eee;
    padding: 10px;
    margin-bottom: 10px;
    border-radius: 5px;
}

.shop-item h4 {
    margin: 0 0 10px 0;
    color: #333;
}

p {
    margin: 4px 0;
}

.delete-btn {
    background-color: #f44336;
    color: white;
    border: none;
    padding: 5px 10px;
    cursor: pointer;
    margin-top: 10px;
}
</style>