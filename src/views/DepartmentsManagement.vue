<template>
  <AppLayout>
    <div class="p-6">
      <div class="mb-6 flex items-center justify-between">
        <div>
          <button
              @click="$router.back()"
              class="text-gray-600 hover:text-gray-900 flex items-center mb-2"
          >
            <ArrowLeftIcon class="h-5 w-5 mr-2" />
            Zurück
          </button>
          <h2 class="text-2xl font-normal tracking-[0.08em] text-gray-600">Organisationseinheiten verwalten</h2>
        </div>
        <button
            @click="openAddDialog"
            class="bg-primary-600 text-white px-4 py-2 rounded-lg hover:bg-primary-700 transition-colors duration-200 flex items-center"
        >
          <PlusIcon class="h-5 w-5 mr-2" />
          Neue Organisationseinheit
        </button>
      </div>

      <div v-if="store.error" class="mb-4 p-4 bg-red-50 text-red-700 rounded-lg">
        {{ store.error }}
      </div>

      <div class="bg-white rounded-lg shadow">
        <div v-if="store.loading" class="p-8 text-center text-gray-500">
          Laden...
        </div>
        <div v-else-if="store.departments.length === 0" class="p-8 text-center text-gray-500">
          Keine Organisationseinheit vorhanden. Klicken Sie auf "Neue Organisationseinheit", um einen hinzuzufügen.
        </div>
        <table v-else class="min-w-full divide-y divide-gray-200">
          <thead class="bg-gray-50">
          <tr>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Name
            </th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Kürzel
            </th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Übergeordnet
            </th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Beschreibung
            </th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Erstellt am
            </th>
            <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">
              Aktionen
            </th>
          </tr>
          </thead>
          <tbody class="bg-white divide-y divide-gray-200">
          <tr v-for="department in store.departments" :key="department.id" class="hover:bg-gray-50">
            <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
              {{ department.name }}
            </td>
            <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
              {{ department.shortName || '-' }}
            </td>
            <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
              {{ department.parentName || '-' }}
            </td>
            <td class="px-6 py-4 text-sm text-gray-500">
              {{ department.description || '-' }}
            </td>
            <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
              {{ formatDate(department.created_at) }}
            </td>
            <td class="px-6 py-4 whitespace-nowrap text-right text-sm font-medium space-x-2">
              <button
                  @click="openEditDialog(department)"
                  class="text-primary-600 hover:text-primary-900"
              >
                <PencilIcon class="h-5 w-5" />
              </button>
              <button
                  @click="openDeleteDialog(department)"
                  class="text-red-600 hover:text-red-900"
              >
                <TrashIcon class="h-5 w-5" />
              </button>
            </td>
          </tr>
          </tbody>
        </table>
      </div>

      <TransitionRoot appear :show="showDialog" as="template">
        <Dialog as="div" @close="closeDialog" class="relative z-50">
          <TransitionChild
              as="template"
              enter="duration-300 ease-out"
              enter-from="opacity-0"
              enter-to="opacity-100"
              leave="duration-200 ease-in"
              leave-from="opacity-100"
              leave-to="opacity-0"
          >
            <div class="fixed inset-0 bg-black bg-opacity-25" />
          </TransitionChild>

          <div class="fixed inset-0 overflow-y-auto">
            <div class="flex min-h-full items-center justify-center p-4 text-center">
              <TransitionChild
                  as="template"
                  enter="duration-300 ease-out"
                  enter-from="opacity-0 scale-95"
                  enter-to="opacity-100 scale-100"
                  leave="duration-200 ease-in"
                  leave-from="opacity-100 scale-100"
                  leave-to="opacity-0 scale-95"
              >
                <DialogPanel class="w-full max-w-lg transform overflow-hidden rounded-2xl bg-white p-6 text-left align-middle shadow-xl transition-all">
                  <DialogTitle as="h3" class="text-lg font-medium leading-6 text-gray-900">
                    {{ dialogMode === 'add' ? 'Neue Organisationseinheit hinzufügen' : 'Organisationseinheit bearbeiten' }}
                  </DialogTitle>

                  <div class="mt-4 space-y-4">
                    <div>
                      <label class="block text-sm font-medium text-gray-700 mb-1">
                        Name <span class="text-red-500">*</span>
                      </label>
                      <input
                          v-model="formName"
                          type="text"
                          placeholder="z.B. Zentrale Dienste"
                          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent"
                      />
                    </div>

                    <div>
                      <label class="block text-sm font-medium text-gray-700 mb-1">
                        Kürzel <span class="text-red-500">*</span>
                      </label>
                      <input
                          v-model="formShortName"
                          type="text"
                          placeholder="z.B. FD 10"
                          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent"
                      />
                    </div>

                    <div>
                      <label class="block text-sm font-medium text-gray-700 mb-1">
                        Übergeordnete Organisationseinheit
                      </label>
                      <select
                          v-model="formParentId"
                          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent"
                      >
                        <option value="">Keine</option>
                        <option v-for="parent in parentOptions" :key="parent.id" :value="parent.id">
                          {{ parent.name }}{{ parent.shortName ? ` (${parent.shortName})` : '' }}
                        </option>
                      </select>
                      <p class="mt-1 text-xs text-gray-500">
                        Die übergeordnete Einheit sieht und bearbeitet auch die Beschlüsse dieser Einheit.
                      </p>
                    </div>

                    <div>
                      <label class="block text-sm font-medium text-gray-700 mb-1">
                        Beschreibung
                      </label>
                      <textarea
                          v-model="formDescription"
                          rows="3"
                          placeholder="z.B. Organisation, Personal, IT-Services"
                          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent resize-none"
                      ></textarea>
                    </div>

                    <div v-if="store.error" class="p-3 bg-red-50 text-red-700 text-sm rounded-md">
                      {{ store.error }}
                    </div>
                  </div>

                  <div class="mt-6 flex justify-end space-x-2">
                    <button
                        type="button"
                        class="px-4 py-2 text-sm font-medium text-gray-700 bg-gray-100 rounded-md hover:bg-gray-200"
                        @click="closeDialog"
                    >
                      Abbrechen
                    </button>
                    <button
                        type="button"
                        class="px-4 py-2 text-sm font-medium text-white bg-primary-600 rounded-md hover:bg-primary-700 disabled:opacity-50 disabled:cursor-not-allowed"
                        @click="saveItem"
                        :disabled="!formName.trim() || !formShortName.trim()"
                    >
                      {{ dialogMode === 'add' ? 'Hinzufügen' : 'Speichern' }}
                    </button>
                  </div>
                </DialogPanel>
              </TransitionChild>
            </div>
          </div>
        </Dialog>
      </TransitionRoot>

      <TransitionRoot appear :show="showDeleteDialog" as="template">
        <Dialog as="div" @close="closeDeleteDialog" class="relative z-50">
          <TransitionChild
              as="template"
              enter="duration-300 ease-out"
              enter-from="opacity-0"
              enter-to="opacity-100"
              leave="duration-200 ease-in"
              leave-from="opacity-100"
              leave-to="opacity-0"
          >
            <div class="fixed inset-0 bg-black bg-opacity-25" />
          </TransitionChild>

          <div class="fixed inset-0 overflow-y-auto">
            <div class="flex min-h-full items-center justify-center p-4 text-center">
              <TransitionChild
                  as="template"
                  enter="duration-300 ease-out"
                  enter-from="opacity-0 scale-95"
                  enter-to="opacity-100 scale-100"
                  leave="duration-200 ease-in"
                  leave-from="opacity-100 scale-100"
                  leave-to="opacity-0 scale-95"
              >
                <DialogPanel class="w-full max-w-md transform overflow-hidden rounded-2xl bg-white p-6 text-left align-middle shadow-xl transition-all">
                  <DialogTitle as="h3" class="text-lg font-medium leading-6 text-gray-900">
                    Organisationseinheit löschen
                  </DialogTitle>
                  <div class="mt-2">
                    <p class="text-sm text-gray-500">
                      Sind Sie sicher, dass Sie "{{ itemToDelete?.name }}" löschen möchten? Diese Aktion kann nicht rückgängig gemacht werden.
                    </p>
                  </div>

                  <div class="mt-4 flex justify-end space-x-2">
                    <button
                        type="button"
                        class="px-4 py-2 text-sm font-medium text-gray-700 bg-gray-100 rounded-md hover:bg-gray-200"
                        @click="closeDeleteDialog"
                    >
                      Abbrechen
                    </button>
                    <button
                        type="button"
                        class="px-4 py-2 text-sm font-medium text-white bg-red-600 rounded-md hover:bg-red-700"
                        @click="confirmDelete"
                    >
                      Löschen
                    </button>
                  </div>
                </DialogPanel>
              </TransitionChild>
            </div>
          </div>
        </Dialog>
      </TransitionRoot>
    </div>
  </AppLayout>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useManagementStore, type Department } from '../stores/management'
import { ArrowLeftIcon, PlusIcon, PencilIcon, TrashIcon } from '@heroicons/vue/24/outline'
import { Dialog, DialogPanel, DialogTitle, TransitionChild, TransitionRoot } from '@headlessui/vue'
import AppLayout from '../components/AppLayout.vue'

const store = useManagementStore()

const showDialog = ref(false)
const showDeleteDialog = ref(false)
const dialogMode = ref<'add' | 'edit'>('add')
const formName = ref('')
const formShortName = ref('')
const formDescription = ref('')
const formParentId = ref('')
const editingItem = ref<Department | null>(null)
const itemToDelete = ref<Department | null>(null)

const parentOptions = computed(() => store.selectableParentDepartments(editingItem.value?.id ?? null))

onMounted(() => {
  store.loadDepartments()
})

function formatDate(dateString: string): string {
  return new Date(dateString).toLocaleDateString('de-DE')
}

function openAddDialog() {
  dialogMode.value = 'add'
  formName.value = ''
  formShortName.value = ''
  formDescription.value = ''
  formParentId.value = ''
  editingItem.value = null
  store.error = null
  showDialog.value = true
}

function openEditDialog(department: Department) {
  dialogMode.value = 'edit'
  formName.value = department.name
  formShortName.value = department.shortName || ''
  formDescription.value = department.description || ''
  formParentId.value = department.parentId || ''
  editingItem.value = department
  store.error = null
  showDialog.value = true
}

function closeDialog() {
  showDialog.value = false
  formName.value = ''
  formShortName.value = ''
  formDescription.value = ''
  formParentId.value = ''
  editingItem.value = null
}

async function saveItem() {
  if (!formName.value.trim() || !formShortName.value.trim()) return

  try {
    if (dialogMode.value === 'add') {
      await store.addDepartment(
          formName.value.trim(),
          formShortName.value.trim(),
          formDescription.value.trim() || undefined,
          formParentId.value || null
      )
    } else if (editingItem.value) {
      await store.updateDepartment(
          editingItem.value.id,
          formName.value.trim(),
          formShortName.value.trim(),
          formDescription.value.trim() || undefined,
          formParentId.value || null
      )
    }
    closeDialog()
  } catch (error) {
    console.error('Error saving department:', error)
  }
}

function openDeleteDialog(department: Department) {
  itemToDelete.value = department
  showDeleteDialog.value = true
}

function closeDeleteDialog() {
  showDeleteDialog.value = false
  itemToDelete.value = null
}

async function confirmDelete() {
  if (!itemToDelete.value) return

  try {
    await store.deleteDepartment(itemToDelete.value.id)
    closeDeleteDialog()
  } catch (error) {
    console.error('Error deleting department:', error)
  }
}
</script>
