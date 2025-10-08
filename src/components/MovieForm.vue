<script setup>
const props = defineProps({
    showFormAdd: Boolean,
    showFormUpdate: Boolean,
    error: Object,
    form: Object,
    genres: Array,
});
const emit = defineEmits([
    "handle-submit",
    "cancel-movie",
    "name-check",
    "image-check",
    "genre-check",
]);
const handleSubmitEmit = () => {
    emit("handle-submit");
};
const cancelMovieEmit = () => {
    emit("cancel-movie");
};
const genreCheckEmit = () => {
    emit("genre-check", props.form.genres);
};

function errorNameShow() {
    props.error.name = emit("name-check", props.form.name);
}
function errorImageShow() {
    props.error.image = emit("image-check", props.form.image);
}
</script>
<template>
    <form
        @submit.prevent="handleSubmitEmit"
        @click.stop
        action=""
        class="form-element"
    >
        <label for="name" class="label-element">Name:</label>
        <input
            v-model="form.name"
            name="name"
            type="text"
            placeholder="Please type a name"
            required
            class="input-element"
            @blur="errorNameShow"
        />
        <div v-if="!error.name" class="error">Please type a correct name</div>

        <label for="description" class="label-element">Description:</label>
        <textarea
            v-model="form.description"
            name="description"
            id=""
            cols="30"
            rows="10"
            class="textarea-element"
        ></textarea>
        <label for="image" class="label-element">Image:</label>
        <input
            v-model="form.image"
            name="image"
            type="text"
            placeholder="Please type an image link"
            class="input-element"
            @blur="errorImageShow"
        />
        <div v-if="!error.image" class="error">
            Please type a correct image link
        </div>
        <label for="genre" class="label-element">Genre:</label>
        <select
            v-model="form.genres"
            @change="genreCheckEmit"
            name="genre"
            id=""
            class="select-element"
            multiple
            required
        >
            <option value="" disabled selected>Select a genre</option>

            <option v-for="genre of genres" :key="genre" :value="genre">
                {{ genre }}
            </option>
        </select>
        <div v-if="!error.genre" class="error">Please select the genres</div>

        <div class="in-the-theaters-container">
            <label for="in-the-theaters" class="label-element"
                >In the theaters:</label
            >
            <input
                v-model="form.inTheaters"
                name="in-the-theaters"
                type="checkbox"
                class="chexbox-input-element"
            />
        </div>
        <div class="form-bottom-buttons-container">
            <div v-if="showFormAdd" class="submit-button-container">
                <button class="submit-button">Create New Movie</button>
            </div>
            <div v-if="showFormUpdate" class="submit-button-container">
                <button class="submit-button">Update Movie</button>
            </div>
            <button
                v-if="showFormAdd || showFormUpdate"
                @click="cancelMovieEmit"
                class="cancel-button"
            >
                Cancel
            </button>
        </div>
    </form>
</template>
<style scoped>
.form-element {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    width: 100%;
    max-width: 1000px;
}
.input-element,
.textarea-element,
.select-element {
    width: 100%;
    margin: 10px 0;
}
.error {
    color: #ac3434;
}
.label-element {
    color: #fff;
    margin-right: 10px;
}
.in-the-theaters-container {
    display: flex;
    flex-direction: row;
}
.form-bottom-buttons-container {
    display: flex;
    flex-direction: row;
    justify-content: flex-end;
    width: 100%;
    margin: 0 0 10px;
}
.submit-button-container {
    margin-right: 5px;
}
.submit-button {
    color: #fff;
    padding: 4px;
    border: 1px solid #000000;
    border-radius: 10px;
    background-color: #00a0eb;
}
.cancel-button {
    color: #fff;
    padding: 4px;
    border: 1px solid #000000;
    border-radius: 10px;
    background-color: rgb(92, 92, 92);
}
</style>
