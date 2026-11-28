<script setup lang="ts">
import { ref } from 'vue'
import AtosTimeline from '@/components/AtosTimeline.vue'
import FiltersBar from '@/components/FiltersBar.vue'
import KpiCards from '@/components/KpiCards.vue'
import NomeacoesTable from '@/components/NomeacoesTable.vue'
import ProgressoPorVaga from '@/components/ProgressoPorVaga.vue'
import { fmtData, useNomeacoes } from '@/composables/useNomeacoes'

const { loading, error, ultimoAto, filtrados } = useNomeacoes()

type Aba = 'geral' | 'candidatos'
const aba = ref<Aba>(new URLSearchParams(location.search).has('q') ? 'candidatos' : 'geral')

function irParaCandidatos() {
  aba.value = 'candidatos'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <div class="faixa-aviso">
    Painel independente e <strong>não oficial</strong>, feito com dados públicos do TRF4.
  </div>
  <header class="topo-trf4">
    <div class="topo-conteudo">
      <div>
        <p class="eyebrow">Concurso Público · Edital nº 01/2025</p>
        <h1>Nomeações <strong>TRF4</strong></h1>
        <p class="sub">Tribunal Regional Federal da 4ª Região · JFRS · JFSC · JFPR</p>
      </div>
      <p v-if="ultimoAto" class="atualizado">
        Atualizado até o ato <strong>{{ ultimoAto.ato }}</strong><br />
        {{ fmtData.format(ultimoAto.data) }}
      </p>
    </div>
  </header>

  <div class="app">
    <p v-if="loading" class="card estado">Carregando nomeações…</p>
    <p v-else-if="error" class="card estado erro">{{ error }}</p>

    <template v-else>
      <KpiCards />
      <FiltersBar />

      <nav class="abas" role="tablist">
        <button
          role="tab"
          :aria-selected="aba === 'geral'"
          :class="{ on: aba === 'geral' }"
          @click="aba = 'geral'"
        >
          Visão geral
        </button>
        <button
          role="tab"
          :aria-selected="aba === 'candidatos'"
          :class="{ on: aba === 'candidatos' }"
          @click="aba = 'candidatos'"
        >
          Candidatos <span class="count">{{ filtrados.length }}</span>
        </button>
      </nav>

      <main v-if="aba === 'geral'" class="geral" role="tabpanel">
        <AtosTimeline />
        <ProgressoPorVaga @ver="irParaCandidatos" />
      </main>
      <main v-else role="tabpanel">
        <NomeacoesTable />
      </main>
    </template>

    <footer class="rodape muted">
      Fonte: lista de candidatos nomeados publicada pelo TRF4 (dataset <code>nomeacoes.json</code>).
      Para atualizar, gere o arquivo com <code>python3 scripts/gerar_dataset.py</code>.<br />
      Este painel não é mantido pelo TRF4. Consulte sempre as publicações oficiais em
      <a href="https://www.trf4.jus.br" target="_blank" rel="noopener">trf4.jus.br</a>.
    </footer>
  </div>
</template>

<style scoped>
.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px 16px 40px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.faixa-aviso {
  background: var(--trf-cinza-escuro);
  color: #fff;
  font-size: 13px;
  text-align: center;
  padding: 6px 16px;
}
.topo-trf4 {
  background: var(--header-bg);
  color: var(--header-text);
  border-bottom: 10px solid var(--trf-azul);
  box-shadow: inset 0 -4px 0 #fff;
}
.topo-conteudo {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px 16px 30px;
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 16px;
  flex-wrap: wrap;
}
.eyebrow {
  margin: 0;
  font-size: 12px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  opacity: 0.9;
}
h1 {
  margin: 2px 0;
  font-size: 34px;
  font-weight: 300;
  letter-spacing: -0.01em;
}
h1 strong {
  font-weight: 900;
}
.sub {
  margin: 0;
  font-size: 14px;
  opacity: 0.92;
}
.atualizado {
  margin: 0;
  text-align: right;
  font-size: 14px;
  background: rgb(255 255 255 / 0.14);
  padding: 8px 12px;
  border-radius: var(--radius);
}
.estado {
  padding: 24px;
  text-align: center;
}
.erro {
  color: #c0392b;
}
.abas {
  display: flex;
  gap: 4px;
  border-bottom: 1px solid var(--border);
}
.abas button {
  border: 0;
  background: none;
  padding: 10px 14px;
  font-weight: 600;
  color: var(--text-2);
  cursor: pointer;
  border-bottom: 2px solid transparent;
  margin-bottom: -1px;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}
.abas button.on {
  color: var(--accent-text);
  border-bottom: 3px solid var(--cta);
}
.count {
  font-size: 12px;
  background: var(--surface-2);
  border-radius: 999px;
  padding: 0 8px;
}
.geral {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.rodape a {
  color: var(--accent-text);
}
.rodape {
  line-height: 1.7;
  font-size: 12px;
  text-align: center;
  margin-top: 16px;
}
@media (max-width: 520px) {
  .atualizado {
    text-align: left;
  }
  h1 {
    font-size: 28px;
  }
}
</style>
