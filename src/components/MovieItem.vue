<script setup>
import { StarIcon, TrashIcon, PencilIcon } from "@heroicons/vue/16/solid";
const props = defineProps({
    movie: Object,
    form: Object,
});

const emit = defineEmits([
    "copy-into-form",
    "show-toggle-update",
    "delete-movie",
]);
const handleUpdate = (movie) => {
    emit("show-toggle-update");
    emit("copy-into-form", movie);
};
const deleteMovieEmit = (movie) => {
    emit("delete-movie", movie);
};

const getStarClass = (n, rating) => {
    return {
        "yellow-star": n <= rating,
        "grey-star": n > rating,
    };
};
const getLargeStarClass = (movie) => {
    return {
        "yellow-star": movie.rating,
        "grey-star": !movie.rating,
    };
};
const rateMovie = (movie, n) => (movie.rating = n);
</script>
<template>
    <div class="movie-section">
        <div class="movie-image-container">
            <div class="large-star-container">
                <StarIcon
                    class="large-star"
                    :class="getLargeStarClass(movie)"
                />
                <span v-if="!movie.rating" class="large-star-text">-</span>
                <span v-else class="large-star-text">{{ movie.rating }}</span>
            </div>

            <img :src="movie.image" class="movie-image" />
        </div>

        <div class="about-movie-section">
            <div class="movie-name">{{ movie.name }}</div>
            <div class="genres">
                <span
                    v-for="genre in movie.genres"
                    :key="genre"
                    class="movie-genre"
                >
                    {{ genre }}
                </span>
            </div>
            <p class="movie-description">{{ movie.description }}</p>
            <div class="bottom-row-container">
                <div class="rating-container">
                    <span class="rating"
                        >Rating:
                        <span v-if="!movie.rating">?</span>
                        <span v-else>{{ movie.rating }} </span> /5
                    </span>
                    <div
                        v-for="n in 5"
                        :key="n"
                        class="rating-button"
                        role="button"
                        @click="rateMovie(movie, n)"
                    >
                        <StarIcon
                            :class="getStarClass(n, movie.rating)"
                            class="star-icon"
                        />
                    </div>
                </div>
                <span
                    role="button"
                    class="update-button"
                    @click="handleUpdate(movie)"
                >
                    <PencilIcon class="pencil-icon" />
                </span>
                <span
                    role="button"
                    class="delete-button"
                    @click="deleteMovieEmit(movie)"
                >
                    <TrashIcon class="trash-icon" />
                </span>
            </div>
        </div>
    </div>
</template>
<style scoped>
.movie-section {
    display: flex;
    flex-direction: column;
    align-items: stretch;
    width: 33%;
    padding: 10px;
}
.movie-image-container {
    width: 100%;
    position: relative;
}
.large-star-container {
    position: absolute;
    top: 0;
    right: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    min-width: 15%;
    min-height: 15%;
    width: 60px;
    height: 60px;
}
.large-star {
    position: relative;
    width: 100%;
}
.large-star-text {
    position: absolute;
}
.grey-star ~ .large-star-text {
    color: #49003f;
    font-size: 26px;
}
.yellow-star ~ .large-star-text {
    color: #ac3434;
}
.movie-image {
    width: 100%;
    height: 520px;
    object-fit: cover;
}
.movie-name {
    font-weight: bold;
    font-size: 20px;
    margin: 10px 0;
}
.about-movie-section {
    background-color: #fff;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 10px;
}
.movie-description {
    width: 100%;
    height: 150px;
    overflow: auto;
    margin: 10px 0;
}
.genres {
    display: flex;
    flex-direction: row;
}
.movie-genre {
    background-color: #00a0eb;
    border-radius: 25px;
    color: #fff;
    font-weight: bold;
    padding: 5px;
    margin-right: 10px;
}
.bottom-row-container {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    width: 100%;
    margin: 0 0 10px;
}
.submit-button-container {
    display: flex;
    flex-direction: row-reverse;
    width: 100%;
    margin: 0 0 10px;
}
.rating-container {
    display: flex;
    align-items: end;
    flex-grow: 1;
}
.rating {
    margin-right: 7px;
}
.star-icon,
.trash-icon,
.pencil-icon {
    width: 20px;
    height: 20px;

    display: inline;
}
.yellow-star {
    color: rgb(255, 198, 12);
}
.grey-star {
    color: rgb(92, 92, 92);
}
.update-button,
.delete-button {
    align-self: flex-end;
}
</style>
