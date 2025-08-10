<script setup >
import {reactive} from "vue";

const test = reactive({
  state: {
    items: [
      {
        heading: 'Выберите один правильный ответ.',
        question: 'Какой нормативно-правовой акт утверждает Правила проведения досмотра, дополнительного досмотра, повторного досмотра в целях обеспечения транспортной безопасности? ',
        choices: [
          {
            text: 'приказ Минтранса России от 12 апреля 2010 г. Nº 87;',
            isRight: false,
          },
          {
            text: 'приказ Минтранса России от 04 февраля 2025 г. Nº°341',
            isRight: true,
          },
          {
            text: 'приказ Минтранса России от 6 марта 2011 г. Nº 171;',
            isRight: false,
          },
          {
            text: 'приказ Минтранса России от 11 февраля 2010 г. Nº 34.',
            isRight: false,
          },
        ]
      },
      {
        heading: 'Выберите один правильный ответ.',
        question: 'Проведение оценки уязвимости\n' +
            'объектов транспортной инфраструктуры и транспортных\n' +
            'средств, а также категорирование объектов транспортной инфраструктуры являются:',
        choices: [
          {
            text: 'основными задачами обеспечения транспортной безопасности;',
            isRight: true,
          },
          {
            text: 'основными функциями службы авиационной безопасности;',
            isRight: false,
          },
          {
            text: 'основными целями противодействия терроризму;',
            isRight: false,
          },
          {
            text: 'основными целями обеспечения транспортной безопасности.',
            isRight: false,
          },
        ]
      },
      {
        heading: 'Выберите один правильный ответ.',
        question: 'К основным принципам обеспечения транспортной безопасности не относится:',
        choices: [
          {
            text: 'разработка и реализация мер по обеспечению транспортной безопасности;',
            isRight: true,
          },
          {
            text: 'непрерывность;',
            isRight: false,
          },
          {
            text: 'интеграция в международные системы безопасности; ',
            isRight: false,
          },
          {
            text: 'законность',
            isRight: false,
          },
        ]
      },
      {
        heading: 'Выберите один правильный ответ.',
        question: 'K\n' +
        'федеральному органу исполнительной власти, который осуществляет выработку\n' +
        'государственной политики в области обеспечения транспортной безопасности, относится:',
        choices: [
          {
            text: 'Министерство внутренних дел Российской Федерации;',
            isRight: false,
          },
          {
            text: 'Министерство образования и науки Российской Федерации;',
            isRight: false,
          },
          {
            text: 'Министерство транспорта Российской Федерации;',
            isRight: true,
          },
          {
            text: 'Министерство финансов Российской Федерации.',
            isRight: false,
          },
        ]
      },{
        heading: 'Выберите один правильный ответ.',
        question: 'Акт незаконного вмешательства - это:',
        choices: [
          {
            text: 'противоправное действие (бездействие), в том числе террористический акт, угрожающее безопасной деятельности транспортного комплекса, повлекшее за собой причинение вреда жизни и здоровью злюдей, материальный ущерб либо создавшее угрозу наступления таких последствий;',
            isRight: true,
          },
          {
            text: 'угроза жизни и здоровью граждан;',
            isRight: false,
          },
          {
            text: 'захват воздушного судна с целью получения выкупа;',
            isRight: false,
          },
          {
            text: 'действие (бездействие), повлекшее наступление тяжких последствий.',
            isRight: false,
          },
        ]
      },{
        heading: 'Выберите один правильный ответ.',
        question: 'Транспортная безопасность - состояние защищенности объектов транспортной инфраструктуры и транспортных средств от:',
        choices: [
          {
            text: 'актов незаконного вмешательства;',
            isRight: true,
          },
          {
            text: 'угроз, влекущих за собой нарушение пропускного режима данного объекта;',
            isRight: false,
          },
          {
            text: 'нанесения любого ущерба;',
            isRight: false,
          },
          {
            text: 'от несанкционированного доступа к информации.',
            isRight: false,
          },
        ]
      },
    ]
  },
  selectChoice (itemIndex, choiceIndex) {
    if (this.state.items[itemIndex].choices.some(i => i.selected)) return false
    this.state.items[itemIndex].choices[choiceIndex].selected = true;
  }
})
</script>

<template>
  <div class="test">
    <div class="test__items">
      <div v-for="(item, index) in test.state.items" class="test__item">
        <div class="test__heading">
          {{ index + 1 }}. {{ item.heading }}
        </div>
        <div class="test__question">
          {{ item.question }}
        </div>
        <div class="test__choices">
          <div
              v-for="(choice, choiceIndex) in item.choices"
              class="test__choice"
              :class="{
                test__choice_right: choice.isRight && item.choices.some(i => i.selected),
                test__choice_wrong: !choice.isRight && choice.selected
             }"
              @click="test.selectChoice(index, choiceIndex)"
          >
            {{ choiceIndex + 1 }}. {{ choice.text }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.test {
  background-color: #fff;
  color: black;

  &__items {
    display: grid;
    grid-gap: 32px;
  }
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
