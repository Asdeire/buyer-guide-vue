<template>
    <div class="custom-input">
        <label v-if="label">{{ label }}</label>
        <input 
            :value="modelValue" 
            @input="emitValue" 
            :placeholder="placeholder" 
            :maxlength="maxlength"
            required 
        />
    </div>
</template>

<script>
export default {
    name: 'CustomInput',
    props: {
        modelValue: String,
        modelModifiers: {
            default: () => ({})
        },
        label: String,
        placeholder: String,
        mask: String,
        maxlength: {
            type: [Number, String],
            default: null
        }
    },
    methods: {
        applyMask(value, mask) {
            if (!mask) return value;

            let result = '';
            let valueIndex = 0;

            for (let i = 0; i < mask.length && valueIndex < value.length; i++) {
                if (mask[i] === 'X') {
                    result += value[valueIndex];
                    valueIndex++;
                } else {
                    result += mask[i];
                    if (value[valueIndex] === mask[i]) {
                        valueIndex++;
                    }
                }
            }

            return result;
        },
        emitValue(event) {
            let value = event.target.value;

            if (this.modelModifiers.numberOnly) {
                value = value.replace(/[^0-9]/g, '');
            }

            if (this.modelModifiers.capitalize && value.length > 0) {
                value = value.charAt(0).toUpperCase() + value.slice(1);
            }

            if (this.mask) {
                value = this.applyMask(value, this.mask);
            }

            this.$emit('update:modelValue', value);
        }
    }
}
</script>

<style scoped>
.custom-input {
    margin-bottom: 10px;
}

input {
    padding: 5px;
    width: 100%;
    box-sizing: border-box;
}
</style>