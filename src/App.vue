<template>
  <div class="app">
    <header>
      <h1>SurveyJS Vue Demo</h1>
    </header>

    <main>
      <SurveyComponent :model="survey" />

      <div v-if="results" class="results">
        <h2>Submitted Results</h2>
        <pre>{{ JSON.stringify(results, null, 2) }}</pre>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { SurveyComponent } from 'survey-vue3-ui'
import { Model } from 'survey-core'
import 'survey-core/survey-core.min.css'
import { DefaultLight } from 'survey-core/themes'
import { surveyJson } from './surveyConfig.js'

const results = ref(null)

const survey = new Model(surveyJson)
survey.applyTheme(DefaultLight)

survey.onComplete.add((sender) => {
  results.value = sender.data
})
</script>

<style>
*, *::before, *::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #f5f5f5;
  color: #333;
}

.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

header {
  background: #1a73e8;
  color: white;
  padding: 1rem 2rem;
}

header h1 {
  margin: 0;
  font-size: 1.5rem;
}

main {
  flex: 1;
  padding: 2rem;
  max-width: 860px;
  margin: 0 auto;
  width: 100%;
}

.results {
  margin-top: 2rem;
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 1px 4px rgba(0,0,0,0.1);
}

.results h2 {
  margin-top: 0;
}

.results pre {
  background: #f0f4ff;
  padding: 1rem;
  border-radius: 4px;
  overflow: auto;
  font-size: 0.875rem;
}
</style>
