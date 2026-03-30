<template>
    <div class="shop-list">
        <h3 v-if="shops.length === 0">Список магазинів порожній.</h3>
        <ShopItem v-for="shop in shops" :key="shop.id" :shop="shop" @remove-shop="$emit('remove-shop', $event)" />
    </div>
</template>

<script>
import ShopItem from './ShopItem.vue';

export default {
    name: 'ShopList',
    components: { ShopItem },
    props: {
        shops: {
            type: Array,
            required: true
        }
    }
}
</script>