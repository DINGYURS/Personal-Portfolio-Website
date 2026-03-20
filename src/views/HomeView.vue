<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { RouterLink } from 'vue-router'

import { useCounterStore } from '@/stores/counter'
import request from '@/utils/request'

const counterStore = useCounterStore()
const { count, doubled } = storeToRefs(counterStore)

const requestBaseURL = request.defaults.baseURL ?? '/api'
</script>

<template>
  <div
    class="min-h-screen bg-[radial-gradient(circle_at_top,_#dbeafe,_transparent_40%),linear-gradient(180deg,_#f8fafc_0%,_#eef2ff_48%,_#e0f2fe_100%)]"
  >
    <main
      class="mx-auto flex min-h-screen w-full max-w-6xl items-center px-6 py-16 lg:px-8"
    >
      <div class="grid w-full gap-8 lg:grid-cols-[1.1fr_0.9fr]">
        <section class="space-y-6">
          <span
            class="inline-flex items-center rounded-full border border-slate-200/80 bg-white/70 px-4 py-2 text-sm font-medium text-slate-700 shadow-sm backdrop-blur"
          >
            Vue 3 + TypeScript Initialization Stack
          </span>

          <div class="space-y-4">
            <h1
              class="max-w-3xl text-4xl font-semibold tracking-tight text-slate-950 md:text-5xl"
            >
              Router, Axios, and on-demand Element Plus are ready
            </h1>
            <p class="max-w-2xl text-base leading-7 text-slate-600 md:text-lg">
              This starter now includes routing, an axios request client, Pinia,
              Tailwind utilities, on-demand Element Plus loading, and code style
              enforcement through ESLint and Prettier.
            </p>
          </div>

          <div class="flex flex-wrap gap-3">
            <el-button
              type="primary"
              size="large"
              @click="counterStore.increment"
            >
              Pinia Count: {{ count }}
            </el-button>
            <el-button plain size="large" @click="counterStore.reset">
              Reset
            </el-button>
            <el-button tag="a" href="https://element-plus.org" target="_blank">
              Element Plus Docs
            </el-button>
          </div>

          <div class="grid gap-4 sm:grid-cols-2">
            <article
              class="rounded-3xl border border-white/70 bg-white/80 p-5 shadow-[0_24px_80px_-40px_rgba(15,23,42,0.4)] backdrop-blur"
            >
              <p
                class="text-sm font-medium tracking-[0.24em] text-sky-600 uppercase"
              >
                Current Route
              </p>
              <p class="mt-3 text-3xl font-semibold text-slate-950">/</p>
              <p class="mt-2 text-sm text-slate-500">
                The root component now renders through vue-router and
                RouterView.
              </p>
            </article>

            <article
              class="rounded-3xl border border-white/70 bg-slate-950 p-5 text-white shadow-[0_24px_80px_-40px_rgba(15,23,42,0.65)]"
            >
              <p
                class="text-sm font-medium tracking-[0.24em] text-sky-300 uppercase"
              >
                Axios Base URL
              </p>
              <p class="mt-3 text-3xl font-semibold break-all">
                {{ requestBaseURL }}
              </p>
              <p class="mt-2 text-sm text-slate-300">
                The axios instance reads VITE_API_BASE_URL and falls back to
                /api.
              </p>
            </article>
          </div>
        </section>

        <el-card
          class="rounded-[28px] border-0 bg-white/85 shadow-[0_28px_90px_-48px_rgba(15,23,42,0.55)]"
          shadow="never"
        >
          <template #header>
            <div class="flex items-center justify-between gap-4">
              <div>
                <p
                  class="text-xs font-semibold tracking-[0.24em] text-slate-400 uppercase"
                >
                  Sanity Check
                </p>
                <h2 class="mt-2 text-2xl font-semibold text-slate-950">
                  Starter checklist
                </h2>
              </div>
              <el-tag type="success" effect="dark">Ready</el-tag>
            </div>
          </template>

          <div class="space-y-4">
            <div
              class="flex items-center justify-between rounded-2xl bg-slate-50 px-4 py-3"
            >
              <span class="text-sm font-medium text-slate-700"
                >Element Plus on-demand imports</span
              >
              <el-tag type="success">OK</el-tag>
            </div>
            <div
              class="flex items-center justify-between rounded-2xl bg-slate-50 px-4 py-3"
            >
              <span class="text-sm font-medium text-slate-700"
                >vue-router baseline routing</span
              >
              <el-tag type="success">OK</el-tag>
            </div>
            <div
              class="flex items-center justify-between rounded-2xl bg-slate-50 px-4 py-3"
            >
              <span class="text-sm font-medium text-slate-700"
                >axios request client</span
              >
              <el-tag type="success">OK</el-tag>
            </div>
            <div
              class="flex items-center justify-between rounded-2xl bg-slate-50 px-4 py-3"
            >
              <span class="text-sm font-medium text-slate-700"
                >Pinia, Tailwind, ESLint, Prettier</span
              >
              <el-tag type="success">OK</el-tag>
            </div>
            <div
              class="flex items-center justify-between rounded-2xl bg-slate-50 px-4 py-3"
            >
              <span class="text-sm font-medium text-slate-700"
                >Pinia derived state</span
              >
              <span class="text-sm font-semibold text-slate-900">
                doubled = {{ doubled }}
              </span>
            </div>

            <el-alert
              title="This starter is ready to serve as the base for your next project."
              type="info"
              :closable="false"
              show-icon
            />

            <div class="rounded-2xl border border-slate-200 bg-slate-50 p-4">
              <p class="text-sm font-medium text-slate-800">Router Link Test</p>
              <RouterLink class="mt-2 inline-flex text-sm text-sky-600" to="/">
                Current route: home
              </RouterLink>
            </div>
          </div>
        </el-card>
      </div>
    </main>
  </div>
</template>
