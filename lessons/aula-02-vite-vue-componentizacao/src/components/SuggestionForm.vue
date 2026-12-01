<script setup>
import { ref } from 'vue'

const emit = defineEmits(['sugestao'])

const titulo = ref('')
const descricao = ref('')
const erros = ref({ titulo: '', descricao: '' })
const sucesso = ref(false)

function validar() {
  const t = titulo.value.trim()
  const d = descricao.value.trim()

  erros.value.titulo = ''
  erros.value.descricao = ''

  if (!t) erros.value.titulo = 'O título é obrigatório.'
  else if (t.length < 5 || t.length > 60)
    erros.value.titulo = 'O título deve ter entre 5 e 60 caracteres.'

  if (!d) erros.value.descricao = 'A descrição é obrigatória.'
  else if (d.length < 15 || d.length > 300)
    erros.value.descricao = 'A descrição deve ter entre 15 e 300 caracteres.'

  return !erros.value.titulo && !erros.value.descricao
}

function registrarSugestao() {
  sucesso.value = false
  if (!validar()) return

  emit('sugestao', {
    titulo: titulo.value.trim(),
    descricao: descricao.value.trim()
  })

  titulo.value = ''
  descricao.value = ''
  erros.value = { titulo: '', descricao: '' }
  sucesso.value = true
}

function limparFormulario() {
  titulo.value = ''
  descricao.value = ''
  erros.value = { titulo: '', descricao: '' }
  sucesso.value = false
}

function editarTitulo() {
  sucesso.value = false
  erros.value.titulo = ''
}

function editarDescricao() {
  sucesso.value = false
  erros.value.descricao = ''
}
</script>

<template>
  <section class="suggestion-form">
    <h2>Enviar uma sugestão de melhoria</h2>
    <p>Compartilhe uma ideia para melhorar o contexto do nosso projeto.</p>

    <form @submit.prevent="registrarSugestao">
      <div class="form-group">
        <label for="titulo">Título da sugestão</label>
        <input
          id="titulo"
          v-model="titulo"
          type="text"
          minlength="5"
          maxlength="60"
          placeholder="Ex.: Melhorar a organização dos projetos"
          :aria-invalid="Boolean(erros.titulo)"
          aria-describedby="erro-titulo"
          @input="editarTitulo"
        />
        <small v-if="erros.titulo" id="erro-titulo" role="alert">
          {{ erros.titulo }}
        </small>
        <small>{{ titulo.trim().length }}/60 caracteres</small>
      </div>

      <div class="form-group">
        <label for="descricao">Descrição da melhoria</label>
        <textarea
          id="descricao"
          v-model="descricao"
          minlength="15"
          maxlength="300"
          rows="5"
          placeholder="Explique como essa melhoria poderia funcionar..."
          :aria-invalid="Boolean(erros.descricao)"
          aria-describedby="erro-descricao"
          @input="editarDescricao"
        ></textarea>
        <small v-if="erros.descricao" id="erro-descricao" role="alert">
          {{ erros.descricao }}
        </small>
        <small>{{ descricao.trim().length }}/300 caracteres</small>
      </div>

      <div class="form-actions">
        <button type="submit">Registrar sugestão</button>
        <button type="button" @click="limparFormulario">
          Limpar formulário
        </button>
      </div>

      <p v-if="sucesso" class="success-message" role="status">
        Sugestão registrada nesta sessão!
      </p>
    </form>
  </section>
</template>

<style scoped>
.suggestion-form {
  margin: 24px 0;
  padding: 24px;
  border: 1px solid #d1d5db;
  border-radius: 12px;
}
.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 18px;
}
.form-group input,
.form-group textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  border: 1px solid #9ca3af;
  border-radius: 6px;
  font: inherit;
}
.form-group input:focus,
.form-group textarea:focus {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
.form-group small {
  font-size: .85rem;
}
.form-group small[role="alert"] {
  color: #b91c1c;
  font-weight: 600;
}
.form-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
.form-actions button {
  padding: 10px 16px;
  border: 0;
  border-radius: 6px;
  cursor: pointer;
  font: inherit;
}
.form-actions button[type="submit"] {
  background: #2563eb;
  color: white;
}
.form-actions button[type="button"] {
  background: #e5e7eb;
  color: #111827;
}
.success-message {
  color: #166534;
  font-weight: 600;
}
</style>
