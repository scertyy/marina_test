<script setup lang="ts">
defineProps<{
  question: {
    heading: string,
    question: string,
    choices: Array<{text: string, isRight: boolean, selected?: boolean}>
  }
}>()

defineEmits(['selectChoice'])
</script>

<template>
  <div class="question-card">
    <div class="question-card__item">
      <div class="question-card__heading">
        Выберите один правильный ответ.
      </div>
      <div class="question-card__question">
        {{ question.question }}
      </div>
      <div class="question-card__choices">
        <div
            v-for="(choice, choiceIndex) in question.choices"
            class="question-card__choice"
            :class="{
                'question-card__choice_right': choice.isRight && question.choices.some(i => i.selected),
                'question-card__choice_wrong': !choice.isRight && choice.selected
             }"
            @click="$emit('selectChoice', choiceIndex)"
        >
          {{ choiceIndex + 1 }}. {{ choice.text }}
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.question-card {
  min-height: 500px;
  &__heading {
    font-weight: bold;
    font-size: 20px;
  }
  &__question {
    font-size: 20px;
    font-weight: bold;
  }
  &__choices {
    display: grid;
    grid-gap: 5px;
    margin-top: 16px;
  }
  &__choice {
    font-size: 20px;
    color: black;
    padding: 6px;
    background: #e5e5e5;
    border-radius: 4px;
    font-weight: bold;
    cursor: pointer;
    &_wrong {
      color: red;
    }
    &_right {
      color: green;
    }
  }
}
</style>