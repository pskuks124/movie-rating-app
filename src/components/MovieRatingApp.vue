<script setup>
import { items } from "../movies.json";
import { ref, reactive, computed } from "vue";
import { generateId } from "../util/IdGenerator";
import MovieItem from "./MovieItem.vue";
import MovieForm from "./MovieForm.vue";

const movies = ref(items);
const showFormAdd = ref(false);
const showFormUpdate = ref(false);

const form = reactive({
    id: null,
    name: "",
    description: null,
    image: null,
    genres: [],
    inTheaters: false,
});
const error = reactive({
    name: true,
    image: true,
    genre: true,
});
const genres = reactive([
    "Action",
    "Animation",
    "Crime",
    "Comedy",
    "Drama",
    "Horror",
    "Sci-fi",
]);

const averageRatingCount = computed(() => {
    const arr = movies.value.filter((el) => el.rating);
    if (arr.length) {
        return (
            arr.reduce((sum, el) => {
                console.log("current rating", el.rating);
                return sum + el.rating;
            }, 0) / arr.length
        ).toFixed(2);
    } else return "none";
});

const cancelMovie = () => {
    showFormAdd.value ? showToggleAdd() : showToggleUpdate();
    formClear();
};
const resetRatings = () => {
    for (let i = 0; i < movies.value.length; i++) {
        movies.value[i].rating = null;
    }
};

const copyIntoForm = (movie) => {
    form.id = movie.id;
    form.name = movie.name;
    form.description = movie.description;
    form.image = movie.image;
    form.genres = movie.genres;
    form.inTheaters = movie.inTheaters;
};
function hideForm() {
    showFormAdd.value ? showToggleAdd() : cancelMovie();
}
function handleSubmit() {
    showFormUpdate.value ? updateMovie(form.id) : createMovie();
}
function showToggleAdd() {
    showFormAdd.value = !showFormAdd.value;
}
function showToggleUpdate() {
    formClear();
    showFormUpdate.value = !showFormUpdate.value;
}
function deleteMovie(movie) {
    movies.value.splice(indexById(movie.id), 1);
}

function nameCheck(name) {
    error.name = name.trim() !== "";
    return error.name;
}

function imageCheck(string) {
    try {
        new URL(string);
        error.image = true;
    } catch (_) {
        error.image = false;
    }
    return error.image;
}
function genreCheck(genres) {
    error.genre = genres.length > 0;
    return error.genre;
}
function createMovie() {
    if (formValidate()) {
        form.id = generateId();
        movies.value.push(Object.assign({}, form));
        formClear();
        showToggleAdd();
    }
}

function updateMovie(id) {
    if (formValidate()) {
        movies.value[indexById(id)] = Object.assign({}, form);
        formClear();
        showToggleUpdate();
    }
}
function indexById(id) {
    return movies.value.findIndex((el) => el.id === id);
}
function formValidate() {
    error.name = nameCheck(form.name);
    error.image = imageCheck(form.image);
    error.genre = genreCheck(form.genres);
    if (error.name && error.image && error.genre) {
        return true;
    } else {
        if (!error.image) {
            form.image = null;
        }
    }
}
function formClear() {
    form.id = null;
    form.name = "";
    form.description = "";
    form.image = "";
    form.genres = [];
    form.inTheaters = false;
    error.name = true;
    error.image = true;
    error.genre = true;
}
</script>

<template>
    <div class="container">
        <div
            class="form-container"
            v-if="showFormAdd || showFormUpdate"
            role="button"
            @click="hideForm"
        >
            <MovieForm
                :show-form-add="showFormAdd"
                :show-form-update="showFormUpdate"
                :error="error"
                :form="form"
                :genres="genres"
                @handle-submit="handleSubmit"
                @cancel-movie="cancelMovie"
                @name-check="nameCheck"
                @image-check="imageCheck"
                @genre-check="genreCheck"
            />
        </div>
        <div class="top-row-container">
            <div class="top-left-computed-container">
                <span class="total-movies">
                    Total Movies: {{ movies.length }};
                </span>
                <span class="average-rating"
                    >Average Rating: {{ averageRatingCount }}</span
                >
            </div>

            <div class="top-right-buttons-container">
                <button class="reset-ratings-button" @click="resetRatings">
                    Reset Ratings
                </button>
                <button
                    v-if="!showFormAdd && !showFormUpdate"
                    @click="showToggleAdd"
                    class="add-movie-button"
                >
                    Add Movie
                </button>
            </div>
        </div>

        <div class="movies-container">
            <MovieItem
                v-for="movie in movies"
                :key="movie.id"
                :movie="movie"
                :form="form"
                @copy-into-form="copyIntoForm(movie)"
                @delete-movie="deleteMovie(movie)"
                @show-toggle-update="showToggleUpdate()"
            />
        </div>
    </div>
</template>

<style scoped>
.container {
    display: flex;
    flex-direction: column;
}
.form-container {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    backdrop-filter: blur(100px);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
}
.total-movies,
.average-rating {
    color: #fff;
    font-size: 23px;
    margin: 0 10px;
}
.top-row-container {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    width: 100%;
    margin: 0 0 10px;
}

.movies-container {
    display: flex;
    flex-direction: row;
}

.add-movie-button,
.reset-ratings-button {
    color: #fff;
    padding: 4px;
    border: 1px solid #000000;
    border-radius: 10px;
}
.add-movie-button,
.reset-ratings-button {
    background-color: #00a0eb;
}
</style>
