<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ProjectCard from './components/ProjectCard.vue'
import AppFooter from './components/AppFooter.vue'
import SuggestionForm from './components/SuggestionForm.vue'

const totalInteresses = ref(0)
const ultimoInteresse = ref('')

const totalSugestoes = ref(0)
const ultimaSugestao = ref(null)

function registrarInteresse(titulo) {
  totalInteresses.value++
  ultimoInteresse.value = titulo
}

function registrarSugestao(sugestao) {
  totalSugestoes.value++
  ultimaSugestao.value = sugestao
}
</script>

<template>
  <div class="page-shell">
    <AppHeader />

    <main>
      <ProjectCard
        titulo="Comunicação com a comunidade"
        descricao="Facilitar o acesso da comunidade às informações do Projeto Integrador do IFMA."
        @interesse="registrarInteresse"
      />

      <ProjectCard
        titulo="Divulgação de atividades"
        descricao="Divulgar eventos, projetos e atividades acadêmicas para a comunidade."
        @interesse="registrarInteresse"
      />

      <section class="interest-summary">
        <h2>Resumo de interesses</h2>

        <p>
          Total de interesses:
          <strong data-testid="interest-total">{{ totalInteresses }}</strong>
        </p>

        <p v-if="ultimoInteresse">
          Último interesse: {{ ultimoInteresse }}
        </p>

        <p v-else>Nenhum interesse registrado.</p>
      </section>

      <SuggestionForm @sugestao="registrarSugestao" />

      <section class="suggestion-summary" aria-live="polite">
        <h2>Resumo de sugestões</h2>

        <p>
          Total de sugestões válidas:
          <strong data-testid="suggestion-total">{{ totalSugestoes }}</strong>
        </p>

        <div v-if="ultimaSugestao">
          <h3>Última sugestão registrada</h3>

          <p><strong>Título:</strong></p>
          <p data-testid="suggestion-last-title">{{ ultimaSugestao.titulo }}</p>

          <p><strong>Descrição:</strong></p>
          <p data-testid="suggestion-last-description">{{ ultimaSugestao.descricao }}</p>
        </div>

        <p v-else>Nenhuma sugestão registrada nesta sessão.</p>
      </section>
    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.interest-summary,
.suggestion-summary {
  padding: 20px;
  margin-top: 20px;
  background: #edf5ef;
  border: 1px solid #d9e2dc;
  border-radius: 4px;
}

.interest-summary h2,
.suggestion-summary h2 {
  margin-top: 0;
  color: #123d27;
}

.interest-summary p,
.suggestion-summary p {
  line-height: 1.6;
}

.suggestion-summary h3 {
  color: #123d27;
}

.suggestion-summary p {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
</style>
