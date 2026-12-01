<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ProjectCard from './components/ProjectCard.vue'
import AppFooter from './components/AppFooter.vue'
import SuggestionForm from './components/SuggestionForm.vue'

const totalSugestoes = ref(0)
const ultimaSugestao = ref(null)

function registrarSugestao(sugestao) {
  totalSugestoes.value++
  ultimaSugestao.value = sugestao
}
</script>

<template>
  <div class="page-shell">
    <AppHeader />

    <main>
      <ProjectCard />

      <section class="suggestions-section">
        <SuggestionForm @sugestao="registrarSugestao" />

        <div class="suggestions-summary">
          <h2>Resumo das sugestões</h2>
          <p>
            Total de sugestões válidas nesta sessão:
            <strong>{{ totalSugestoes }}</strong>
          </p>

          <div v-if="ultimaSugestao">
            <h3>Última sugestão registrada</h3>
            <p><strong>Título:</strong> {{ ultimaSugestao.titulo }}</p>
            <p><strong>Descrição:</strong> {{ ultimaSugestao.descricao }}</p>
          </div>

          <p v-else>
            Nenhuma sugestão válida foi registrada nesta sessão.
          </p>
        </div>
      </section>
    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.suggestions-section {
  margin: 32px 0;
}
.suggestions-summary {
  padding: 20px;
  border: 1px solid #d1d5db;
  border-radius: 12px;
  margin-top: 20px;
}
</style>
