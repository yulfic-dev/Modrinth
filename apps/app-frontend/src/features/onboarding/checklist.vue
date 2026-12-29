<script setup lang="ts">
import { Button, defineMessages, LanguageSettings, useVIntl } from '@modrinth/ui'
import { ref } from 'vue'

import AppDirectorySettings from '@/features/settings/system/resource-management-settings/app-directory/index.vue'
import { hideOnboardingChecklist } from '@/helpers/onboarding-checklist'
import { get, set } from '@/helpers/settings.ts'
import { injectOnboardingChecklist } from '@/providers/onboarding-checklist'

const { formatMessage } = useVIntl()
const {
	isReady,
	showChecklist,
} = injectOnboardingChecklist()

const currentStep = ref(1)
const isProcessing = ref(false)

const messages = defineMessages({
	welcome: {
		id: 'onboarding-checklist.welcome',
		defaultMessage: 'Welcome',
	},
	skip: {
		id: 'onboarding-checklist.skip',
		defaultMessage: 'Skip',
	},
	continue: {
		id: 'onboarding-checklist.continue',
		defaultMessage: 'Continue',
	},
	back: {
		id: 'onboarding-checklist.back',
		defaultMessage: 'Back',
	},
	selectLanguage: {
		id: 'onboarding-checklist.select-language',
		defaultMessage: 'Select your language',
	},
	appDirectory: {
		id: 'app.settings.resource-management.app-directory.title',
		defaultMessage: 'App directory',
	},
	appDirectoryDescription: {
		id: 'app.settings.resource-management.app-directory.description',
		defaultMessage: 'Where Modrinth App stores instances and other files.',
	},
})

async function persistLocale(locale: string): Promise<void> {
	try {
		const settings = await get()
		if (settings.locale === locale) return
		await set({ ...settings, locale })
	} catch (error) {
		console.error('Failed to persist locale:', error)
	}
}

async function skipOnboarding() {
	if (isProcessing.value) return
	isProcessing.value = true

	try {
		await hideOnboardingChecklist()
	} catch (error) {
		console.error('Failed to hide onboarding checklist:', error)
	} finally {
		isProcessing.value = false
	}
}

async function nextStep() {
	if (isProcessing.value) return
	isProcessing.value = true

	try {
		if (currentStep.value === 2) {
			// Последняя страница - закрываем онбординг
			await hideOnboardingChecklist()
		} else {
			currentStep.value++
		}
	} catch (error) {
		console.error('Failed to complete onboarding step:', error)
	} finally {
		isProcessing.value = false
	}
}

function previousStep() {
	if (isProcessing.value) return
	if (currentStep.value > 1) {
		currentStep.value--
	}
}
</script>

<template>
	<div
		v-if="isReady && showChecklist"
		class="fixed inset-0 z-[100] flex items-center justify-center bg-black/70"
	>
		<div class="w-full max-w-2xl h-[600px] mx-4 rounded-2xl border border-surface-5 bg-bg shadow-2xl overflow-hidden flex flex-col">
			<!-- Step 1: Language Selection -->
			<div v-if="currentStep === 1" class="flex flex-col h-full">
				<div class="p-6 flex-shrink-0">
					<h2 class="text-3xl font-bold text-contrast mb-6 text-center">
						{{ formatMessage(messages.selectLanguage) }}
					</h2>
				</div>

				<div class="px-6 overflow-y-auto flex-1 min-h-0 onboarding-language-settings">
					<LanguageSettings product="app" :persist-locale="persistLocale" />
				</div>

				<div class="p-6 flex-shrink-0 border-0 border-t border-surface-5">
					<div class="flex justify-between gap-3">
						<Button type="outlined" :disabled="isProcessing" @click="skipOnboarding">
							{{ formatMessage(messages.skip) }}
						</Button>
						<Button type="colored" color="brand" :disabled="isProcessing" @click="nextStep">
							{{ formatMessage(messages.continue) }}
						</Button>
					</div>
				</div>
			</div>

			<!-- Step 2: App Directory -->
			<div v-if="currentStep === 2" class="flex flex-col h-full">
				<div class="p-6 flex-shrink-0">
					<h2 class="text-3xl font-bold text-contrast mb-2 text-center">
						{{ formatMessage(messages.appDirectory) }}
					</h2>
					<p class="text-lg text-secondary mb-6 text-center">
						{{ formatMessage(messages.appDirectoryDescription) }}
					</p>
				</div>

				<div class="px-6 overflow-y-auto flex-1 min-h-0 onboarding-directory-settings">
					<AppDirectorySettings />
				</div>

				<div class="p-6 flex-shrink-0 border-0 border-t border-surface-5">
					<div class="flex justify-between gap-3">
						<Button type="outlined" :disabled="isProcessing" @click="skipOnboarding">
							{{ formatMessage(messages.skip) }}
						</Button>
						<div class="flex gap-3">
							<Button type="outlined" :disabled="isProcessing" @click="previousStep">
								{{ formatMessage(messages.back) }}
							</Button>
							<Button type="colored" color="brand" :disabled="isProcessing" @click="nextStep">
								{{ formatMessage(messages.continue) }}
							</Button>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
/* Скрываем заголовок, предупреждение и описание в настройках языка */
.onboarding-language-settings :deep(> div > h2) {
	display: none !important;
}

.onboarding-language-settings :deep(> div > .card-surface) {
	display: none !important;
}

.onboarding-language-settings :deep(> div > p) {
	display: none !important;
}

/* Скрываем заголовок и описание в настройках директории */
.onboarding-directory-settings :deep(section h2) {
	display: none !important;
}

.onboarding-directory-settings :deep(section > div > p) {
	display: none !important;
}
</style>
