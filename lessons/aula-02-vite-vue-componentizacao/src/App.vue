<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ProjectCard from './components/ProjectCard.vue'
import AppFooter from './components/AppFooter.vue'

const totalInteresses = ref(0)
const ultimoInteresse = ref('')

function registrarInteresse(titulo) {
  totalInteresses.value++
  ultimoInteresse.value = titulo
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
    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.interest-summary {
  padding: 20px;
  margin-top: 20px;
  background: #edf5ef;
  border: 1px solid #d9e2dc;
  border-radius: 4px;
}

.interest-summary h2 {
  margin-top: 0;
  color: #123d27;
}

.interest-summary p {
  line-height: 1.6;
}
</style>
