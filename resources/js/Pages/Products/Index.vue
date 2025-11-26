<script setup>
defineProps({
    products: {
        type: Array,
        required: true,
    },
});
</script>

<template>
    <div class="catalog">
        <h1 class="catalog-title">Каталог товаров</h1>
        <div class="products-grid">
            <article
                v-for="product in products"
                :key="product.id"
                class="product-card"
            >
                <img
                    class="product-image"
                    :src="product.image_path"
                    :alt="product.title"
                />
                <div class="product-info">
                    <h2 class="product-title">{{ product.title }}</h2>
                    <p class="product-price">
                        {{ product.price.toLocaleString('ru-RU') }} ₽
                    </p>
                    <p class="product-stock" :class="getStockClass(product.stock)">
                        На складе: {{ product.stock }} шт.
                    </p>
                </div>
            </article>
        </div>
    </div>
</template>

<style scoped>
.catalog {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem 1rem;
}

.catalog-title {
    text-align: center;
    font-size: 2.5rem;
    font-weight: 700;
    color: #1f2937;
    margin-bottom: 3rem;
    line-height: 1.2;
}

.products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 2rem;
    align-items: start;
}

.product-card {
    background: #ffffff;
    border-radius: 12px;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
    overflow: hidden;
    transition: all 0.3s ease;
    border: 1px solid #f3f4f6;
}

.product-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}

.product-image {
    width: 100%;
    height: 220px;
    object-fit: cover;
    display: block;
}

.product-info {
    padding: 1.5rem;
}

.product-title {
    font-size: 1.125rem;
    font-weight: 600;
    color: #111827;
    margin-bottom: 0.75rem;
    line-height: 1.4;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
    min-height: 3.15rem;
}

.product-price {
    font-size: 1.5rem;
    font-weight: 700;
    color: #2563eb;
    margin-bottom: 0.5rem;
    line-height: 1.2;
}

.product-stock {
    font-size: 0.875rem;
    font-weight: 500;
    margin-bottom: 0;
}

.stock-high {
    color: #059669;
}

.stock-medium {
    color: #d97706;
}

.stock-low {
    color: #dc2626;
}


</style>

<script>
export default {
    methods: {
        getStockClass(stock) {
            if (stock === 0) return 'stock-low';
            if (stock <= 5) return 'stock-medium';
            return 'stock-high';
        }
    }
}
</script>