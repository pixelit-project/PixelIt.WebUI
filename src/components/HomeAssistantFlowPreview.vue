<template>
    <div>
        <BmpCanvas v-if="preview" :bmp="preview" width="256" height="64" flush pixel-grid
            class="ha-flow-matrix" role="img" aria-label="Example Home Assistant screen" />
        <p class="text-caption text-center mb-2">
            Example preview<span v-if="unavailable"> · Icon #{{ example.iconId }} unavailable</span>
        </p>
    </div>
</template>

<script>
import BmpCanvas from './BmpCanvas';
import { flowPreview } from '../utils/flowGallery';
import { galleryMetadata } from '../utils/galleryCompatibility';
import { galleryScreenBlock } from '../utils/galleryScreenSource';
import { loadGalleryCatalog } from '../utils/galleryCatalog';

export default {
    name: 'HomeAssistantFlowPreview',
    components: { BmpCanvas },
    props: {
        example: { type: Object, required: true },
    },
    data() {
        return { icon: null, unavailable: false };
    },
    computed: {
        preview() {
            if (this.example.screen) return flowPreview({ screen: this.example.screen });
            const screen = {};
            if (this.icon) screen[this.icon.animated ? 'bitmapAnimation' : 'bitmap'] = this.icon.block;
            if (this.example.text) {
                const x = this.icon ? this.icon.block.size.width + 1 : 0;
                screen.text = { ...this.example.text, position: { x, y: 1 } };
            }
            if (!screen.text && !this.icon) return null;
            return flowPreview({ screen }, this.icon?.animated);
        },
    },
    mounted() {
        if (this.example.iconId === undefined) return;
        if (typeof IntersectionObserver === 'undefined') {
            this.loadIcon();
            return;
        }
        this.iconObserver = new IntersectionObserver(entries => {
            if (!entries.some(entry => entry.isIntersecting)) return;
            this.iconObserver.disconnect();
            this.loadIcon();
        });
        this.iconObserver.observe(this.$el);
    },
    beforeDestroy() {
        this.iconObserver?.disconnect();
        this.disposed = true;
    },
    methods: {
        async loadIcon() {
            const { iconId, iconAnimationDelay, iconLimitLoops } = this.example;
            try {
                const catalog = await loadGalleryCatalog(this.$store, this.$apiServerBaseURL);
                if (this.disposed) return;
                const item = catalog.find(bitmap => Number(bitmap.id) === iconId);
                if (!item) {
                    this.unavailable = true;
                    return;
                }
                const metadata = galleryMetadata(item);
                const limits = { frames: 28, pixels: 1792 };
                if (!metadata.valid || metadata.frames * metadata.width * metadata.height > limits.pixels) {
                    throw new Error('Invalid Gallery icon.');
                }
                const animated = metadata.frames > 1;
                const block = galleryScreenBlock(item, animated, limits, iconAnimationDelay);
                if (animated) block.limitLoops = iconLimitLoops;
                this.icon = { animated, block };
            } catch {
                if (!this.disposed) this.unavailable = true;
            }
        },
    },
};
</script>

<style scoped>
.ha-flow-matrix {
    display: block;
    width: 100%;
    height: auto;
    max-width: 384px;
    margin: 0 auto 4px;
    background: #111820;
    image-rendering: pixelated;
}
</style>
