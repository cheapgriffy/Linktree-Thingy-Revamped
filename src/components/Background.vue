<script setup>
    import { computed, onMounted } from 'vue';
    import { getRandomInt, distanceToPourcentage } from '../scripts/GlobalClasses';
    import { useMouse, useWindowSize } from '@vueuse/core';
    import { paralax_power, curr_bg_image, bg_images } from '../scripts/settings';

    const { x, y } = useMouse();
    const { width, height } = useWindowSize();

    const imageStyle = computed(() => {
        const power = paralax_power.value ?? 0;

        const rawX = distanceToPourcentage(x.value, width.value / 2) * power * -0.1;
        const rawY = distanceToPourcentage(y.value, height.value / 2) * power * -0.1;

        const maxShiftPercent = 8;
        const xPercent = Math.max(-maxShiftPercent, Math.min(maxShiftPercent, rawX));
        const yPercent = Math.max(-maxShiftPercent, Math.min(maxShiftPercent, rawY));

        const safeScale = 1 + (maxShiftPercent * 2) / 100 + 0.08;

        return {
            position: 'fixed',
            inset: '0',
            width: '100%',
            height: '100%',
            objectFit: 'cover',
            objectPosition: 'center',
            transform: `translate3d(${xPercent}%, ${yPercent}%, 0) scale(${safeScale})`,
            transformOrigin: 'center center',
            zIndex: '0',
            pointerEvents: 'none',
            filter: 'blur(5px)',
            willChange: 'transform',
        };
    });

    const setRandomBackground = () => {
        const randomIndex = getRandomInt(0, bg_images.value.length - 1);
        curr_bg_image.value = bg_images.value[randomIndex];
    };

    onMounted(() => {
        setRandomBackground();
    });
</script>

<template>
    <img
        :src="`/assets/Backgrounds/${curr_bg_image}`"
        :style="imageStyle"
        alt="Background"
    >
</template>
