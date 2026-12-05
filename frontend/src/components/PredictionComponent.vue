<script setup>
import { computed, reactive, ref } from "vue";

const API_BASE_URL = import.meta.env.VITE_API_URL ?? "http://localhost:5001";
const form = reactive({
  age: 55,
  sex: 1,
  cp: 0,
  trestbps: 130,
  chol: 250,
  fbs: 0,
  restecg: 1,
  thalach: 150,
  exang: 0,
  oldpeak: 1.0,
  slope: 2,
  ca: 0,
  thal: 2,
});

const loading = ref(false);
const prediction = ref(null);
const error = ref("");

const predictionLabel = computed(() => {
  if (prediction.value === null) return "";
  return prediction.value === 1
    ? "Heart disease likely"
    : "No heart disease predicted";
});

const predictionModifier = computed(() => {
  if (prediction.value === null) return "neutral";
  return prediction.value === 1 ? "danger" : "success";
});

const predictionMeaning = computed(() => {
  if (prediction.value === null) return "";
  return prediction.value === 1
    ? "1 = heart disease present"
    : "0 = no heart disease";
});

const submit = async () => {
  error.value = "";
  prediction.value = null;
  loading.value = true;

  try {
    const response = await fetch(`${API_BASE_URL}/predict`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(form),
    });

    if (!response.ok) {
      const message = await response.text();
      throw new Error(message || "Failed to reach the prediction service.");
    }

    const data = await response.json();
    prediction.value = Number(data.prediction);
  } catch (err) {
    error.value = err instanceof Error ? err.message : String(err);
  } finally {
    loading.value = false;
  }
};

const reset = () => {
  prediction.value = null;
  error.value = "";
};
</script>

<template>
  <section class="prediction-page">
    <div class="hero-panel">
      <div>
        <p class="eyebrow">Heart Disease Predictor</p>
        <h1>Run a live prediction</h1>
        <p class="subtitle">
          Send 13 clinical features to the backend model and receive a
          prediction for possible heart disease. This page matches the fields
          expected by
          <code>/predict</code> in <code>backend/app.py</code>.
        </p>
      </div>
      <div class="summary-card">
        <strong>Backend contract</strong>
        <p>POST <code>/predict</code></p>
        <p>Payload: 13 model features</p>
        <p>Response: <code>{ prediction: 0 | 1 }</code></p>
      </div>
    </div>

    <form class="prediction-form" @submit.prevent="submit">
      <div class="fields-grid">
        <label class="field">
          <span>Age</span>
          <input type="number" v-model.number="form.age" min="1" max="120" />
        </label>

        <label class="field">
          <span>Sex</span>
          <select v-model.number="form.sex">
            <option :value="1">Male</option>
            <option :value="0">Female</option>
          </select>
        </label>

        <label class="field">
          <span>Chest pain type</span>
          <select v-model.number="form.cp">
            <option :value="0">Typical angina</option>
            <option :value="1">Atypical angina</option>
            <option :value="2">Non-anginal pain</option>
            <option :value="3">Asymptomatic</option>
          </select>
        </label>

        <label class="field">
          <span>Resting BP</span>
          <input
            type="number"
            v-model.number="form.trestbps"
            min="80"
            max="220"
          />
        </label>

        <label class="field">
          <span>Cholesterol</span>
          <input type="number" v-model.number="form.chol" min="100" max="600" />
        </label>

        <label class="field">
          <span>Fasting blood sugar</span>
          <select v-model.number="form.fbs">
            <option :value="0">&lt;= 120 mg/dl</option>
            <option :value="1">&gt; 120 mg/dl</option>
          </select>
        </label>

        <label class="field">
          <span>Resting ECG</span>
          <select v-model.number="form.restecg">
            <option :value="0">Normal</option>
            <option :value="1">ST-T wave abnormality</option>
            <option :value="2">Left ventricular hypertrophy</option>
          </select>
        </label>

        <label class="field">
          <span>Max heart rate</span>
          <input
            type="number"
            v-model.number="form.thalach"
            min="60"
            max="220"
          />
        </label>

        <label class="field">
          <span>Exercise induced angina</span>
          <select v-model.number="form.exang">
            <option :value="0">No</option>
            <option :value="1">Yes</option>
          </select>
        </label>

        <label class="field">
          <span>ST depression</span>
          <input
            type="number"
            v-model.number="form.oldpeak"
            step="0.1"
            min="0"
            max="10"
          />
        </label>

        <label class="field">
          <span>Slope</span>
          <select v-model.number="form.slope">
            <option :value="0">Upsloping</option>
            <option :value="1">Flat</option>
            <option :value="2">Downsloping</option>
          </select>
        </label>

        <label class="field">
          <span>Number of vessels</span>
          <input type="number" v-model.number="form.ca" min="0" max="3" />
        </label>

        <label class="field">
          <span>Thalassemia</span>
          <select v-model.number="form.thal">
            <option :value="0">Unknown</option>
            <option :value="1">Fixed defect</option>
            <option :value="2">Normal</option>
            <option :value="3">Reversible defect</option>
          </select>
        </label>
      </div>

      <div class="form-actions">
        <button type="submit" class="primary" :disabled="loading">
          {{ loading ? "Predicting…" : "Predict heart disease" }}
        </button>

        <div class="result-area">
          <div
            v-if="prediction !== null"
            class="inline-result"
            :class="`status-${predictionModifier}`"
          >
            <span class="result-label">{{ predictionLabel }}</span>
            <span class="result-value">
              Model: <code>{{ prediction }}</code>
              <span class="result-meaning">({{ predictionMeaning }})</span>
            </span>
          </div>

          <div v-if="error" class="inline-result status-error">
            <span class="result-label">Request failed</span>
            <span class="result-value">{{ error }}</span>
          </div>
        </div>

        <button
          v-if="prediction !== null || error"
          type="button"
          class="secondary"
          @click="reset"
          :disabled="loading"
        >
          Clear result
        </button>
      </div>
    </form>
  </section>
</template>

<style scoped>
.prediction-page {
  max-width: 1100px;
  margin: 0 auto;
  padding: 16px 24px 40px;
  display: grid;
  gap: 20px;
  font-family: var(--sans);
}

.hero-panel {
  display: grid;
  gap: 20px;
  grid-template-columns: 1.6fr 1fr;
  align-items: start;
}

@media (max-width: 880px) {
  .hero-panel {
    grid-template-columns: 1fr;
  }
}

.eyebrow {
  margin: 0 0 6px;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  font-size: 0.72rem;
  color: var(--accent);
}

h1 {
  margin: 0;
  font-size: clamp(1.4rem, 2vw, 1.9rem);
  line-height: 1.1;
  color: var(--text-h);
}

.subtitle {
  max-width: 66ch;
  margin-top: 8px;
  font-size: 0.9rem;
  color: var(--text);
}

.summary-card {
  padding: 16px 20px;
  border-radius: 20px;
  background: var(--accent-bg);
  border: 1px solid var(--accent-border);
  box-shadow: var(--shadow);
}

.summary-card strong {
  display: block;
  margin-bottom: 8px;
  font-size: 0.9rem;
  color: var(--text-h);
}

.summary-card p {
  font-size: 0.85rem;
  color: var(--text);
}

.summary-card code {
  display: inline-flex;
  margin: 0 0 4px;
  padding: 4px 8px;
  background: var(--code-bg);
}

.prediction-form {
  padding: 24px;
  border-radius: 24px;
  background: var(--bg);
  border: 1px solid var(--border);
  box-shadow: var(--shadow);
  transition: background-color 0.3s ease, border-color 0.3s ease;
}

@media (max-width: 640px) {
  .prediction-form {
    padding: 16px 14px;
  }
}

.fields-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 14px 16px;
}

@media (max-width: 1024px) {
  .fields-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 14px 16px;
  }
}

@media (max-width: 768px) {
  .fields-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px 14px;
  }
}

@media (max-width: 480px) {
  .fields-grid {
    grid-template-columns: 1fr;
    gap: 12px;
  }
}

.field {
  display: grid;
  gap: 4px;
  font-size: 0.85rem;
}

.field span {
  font-weight: 600;
  color: var(--text);
}

.field input,
.field select {
  width: 100%;
  min-height: 38px;
  padding: 0 12px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--bg);
  color: var(--text-h);
  font: inherit;
  font-size: 0.9rem;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    background-color 0.3s ease,
    color 0.3s ease;
}

.field input::placeholder,
.field select::placeholder {
  color: var(--text);
  opacity: 0.7;
}

.field input:hover,
.field select:hover {
  border-color: var(--accent-border);
}

.field input:focus,
.field select:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-bg);
}

.form-actions {
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid var(--border);
  display: flex;
  align-items: flex-start;
  gap: 12px;
  flex-wrap: wrap;
}

.result-area {
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex: 1 1 320px;
  min-width: 0;
}

@media (max-width: 640px) {
  .form-actions {
    flex-direction: column;
  }

  .form-actions button {
    width: 100%;
  }

  .result-area {
    flex-basis: auto;
    width: 100%;
  }
}

button.primary,
button.secondary {
  min-width: 160px;
  padding: 10px 18px;
  border-radius: 999px;
  border: none;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.9rem;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

button.primary {
  background: linear-gradient(135deg, var(--accent), var(--accent-strong));
  color: #ffffff;
  box-shadow: 0 18px 30px var(--accent-bg);
}

button.secondary {
  background: transparent;
  color: var(--text-h);
  border: 1px solid var(--border);
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

button:hover:not(:disabled) {
  transform: translateY(-1px);
}

.inline-result {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  padding: 8px 16px;
  border-radius: 12px;
  border: 1px solid var(--border);
  background: var(--bg);
  min-height: 40px;
  flex: 1 1 auto;
  transition: background-color 0.3s ease, border-color 0.3s ease;
}

.inline-result .result-label {
  font-weight: 600;
  color: var(--text-h);
}

.inline-result .result-value {
  color: var(--text);
  font-size: 0.9em;
}

.inline-result .result-meaning {
  font-size: 0.85em;
  opacity: 0.85;
}

.inline-result.status-success {
  border-color: #12b76a66;
  background: #ecfdf5;
}

.inline-result.status-success .result-label,
.inline-result.status-success .result-value {
  color: #065f46;
}

.inline-result.status-danger {
  border-color: #f0443866;
  background: #fff1f2;
}

.inline-result.status-danger .result-label,
.inline-result.status-danger .result-value {
  color: #9f1239;
}

.inline-result.status-error {
  border-color: #f9731666;
  background: #fff4e5;
}

.inline-result.status-error .result-label,
.inline-result.status-error .result-value {
  color: #9a3412;
}

code {
  background: var(--code-bg);
  padding: 2px 6px;
  border-radius: 6px;
}
</style>
