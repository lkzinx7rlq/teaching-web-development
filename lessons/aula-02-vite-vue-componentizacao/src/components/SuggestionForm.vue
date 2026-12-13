<script setup>
import { ref } from 'vue'

const titulo = ref('')
const descricao = ref('')
const erroTitulo = ref('')
const erroDescricao = ref('')
const sucesso = ref('')

const emit = defineEmits(['sugestao'])

function editarTitulo() {
  erroTitulo.value = ''
  sucesso.value = ''
}

function editarDescricao() {
  erroDescricao.value = ''
  sucesso.value = ''
}

function limpar() {
  titulo.value = ''
  descricao.value = ''
  erroTitulo.value = ''
  erroDescricao.value = ''
  sucesso.value = ''
}

function registrar() {
  const tituloLimpo = titulo.value.trim()
  const descricaoLimpa = descricao.value.trim()

  erroTitulo.value = ''
  erroDescricao.value = ''
  sucesso.value = ''

  if (!tituloLimpo) {
    erroTitulo.value = 'Informe o título.'
  } else if (tituloLimpo.length < 5 || tituloLimpo.length > 60) {
    erroTitulo.value = 'O título deve ter entre 5 e 60 caracteres.'
  }

  if (!descricaoLimpa) {
    erroDescricao.value = 'Informe a descrição.'
  } else if (descricaoLimpa.length < 15 || descricaoLimpa.length > 300) {
    erroDescricao.value = 'A descrição deve ter entre 15 e 300 caracteres.'
  }

  if (erroTitulo.value || erroDescricao.value) return

  emit('sugestao', {
    titulo: tituloLimpo,
    descricao: descricaoLimpa
  })

  limpar()
  sucesso.value = 'Sugestão registrada nesta sessão.'
}
</script>

<template>
  <section class="suggestion-section">
    <h2>Proponha uma melhoria</h2>

    <p>Envie uma sugestão para melhorar a comunicação com a comunidade.</p>

    <form
      data-testid="suggestion-form"
      @submit.prevent="registrar"
      novalidate
    >
      <div class="field">
        <label for="suggestion-title">Título da sugestão</label>
        <small id="title-help">Obrigatório: de 5 a 60 caracteres.</small>

        <input
          id="suggestion-title"
          data-testid="title-input"
          type="text"
          v-model="titulo"
          @input="editarTitulo"
          required
          :aria-invalid="!!erroTitulo"
          :aria-describedby="erroTitulo ? 'title-help title-error' : 'title-help'"
        />

        <p
          v-if="erroTitulo"
          id="title-error"
          data-testid="title-error"
          class="error"
          role="alert"
        >{{ erroTitulo }}</p>
      </div>

      <div class="field">
        <label for="suggestion-description">Descrição da melhoria</label>
        <small id="description-help">Obrigatório: de 15 a 300 caracteres.</small>

        <textarea
          id="suggestion-description"
          data-testid="description-input"
          v-model="descricao"
          @input="editarDescricao"
          rows="5"
          required
          :aria-invalid="!!erroDescricao"
          :aria-describedby="erroDescricao ? 'description-help description-error' : 'description-help'"
        ></textarea>

        <p
          v-if="erroDescricao"
          id="description-error"
          data-testid="description-error"
          class="error"
          role="alert"
        >{{ erroDescricao }}</p>
      </div>

      <div class="actions">
        <button type="submit" data-testid="submit-suggestion">
          Registrar sugestão
        </button>

        <button
          type="button"
          data-testid="clear-suggestion"
          class="clear-button"
          @click="limpar"
        >
          Limpar
        </button>
      </div>

      <p
        v-if="sucesso"
        data-testid="suggestion-success"
        class="success"
        role="status"
      >{{ sucesso }}</p>
    </form>
  </section>
</template>

<style scoped>
.suggestion-section {
  margin-top: 24px;
  padding: 24px;
  background: #f4f7f5;
  border-left: 8px solid #1f8f3a;
}

h2 {
  margin-top: 0;
  color: #123d27;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 20px;
}

label {
  font-weight: 700;
  color: #123d27;
}

small {
  color: #526158;
}

input,
textarea {
  box-sizing: border-box;
  width: 100%;
  padding: 12px;
  font: inherit;
  border: 1px solid #82968a;
  border-radius: 4px;
}

textarea {
  resize: vertical;
}

[aria-invalid="true"] {
  border: 2px solid #b42318;
}

.error {
  margin: 0;
  color: #b42318;
  font-weight: 600;
}

.success {
  color: #005c2e;
  font-weight: 700;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

button {
  padding: 12px 18px;
  font-weight: 700;
  color: white;
  background: #005c2e;
  border: 0;
  border-radius: 4px;
  cursor: pointer;
}

.clear-button {
  background: #526158;
}

input:focus-visible,
textarea:focus-visible,
button:focus-visible {
  outline: 3px solid #b58a00;
  outline-offset: 3px;
}
</style>
