<script setup>
import { ref, onMounted } from 'vue'

// Uses VITE_API_URL when set (Vercel), otherwise the local backend
const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:8081/notes'

const notes = ref([])
const title = ref('')
const content = ref('')
const editingId = ref(null)
const error = ref('')
const loading = ref(false)

async function loadNotes() {
  loading.value = true
  error.value = ''
  try {
    const response = await fetch(API_URL)
    if (!response.ok) throw new Error(`Load failed (${response.status})`)
    notes.value = await response.json()
  } catch (e) {
    error.value = e.message
  } finally {
    loading.value = false
  }
}

async function saveNote() {
  error.value = ''
  if (!content.value.trim()) {
    error.value = "Note content can't be empty"
    return
  }
  const isEdit = editingId.value !== null
  const url = isEdit ? `${API_URL}/${editingId.value}` : API_URL
  try {
    const response = await fetch(url, {
      method: isEdit ? 'PUT' : 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title: title.value, content: content.value })
    })
    if (!response.ok) throw new Error(`Save failed (${response.status})`)
    resetForm()
    await loadNotes()
  } catch (e) {
    error.value = e.message
  }
}

async function deleteNote(note) {
  if (!confirm(`Delete "${note.title || 'Untitled'}"?`)) return
  error.value = ''
  try {
    const response = await fetch(`${API_URL}/${note.id}`, { method: 'DELETE' })
    if (!response.ok) throw new Error(`Delete failed (${response.status})`)
    if (editingId.value === note.id) resetForm()
    await loadNotes()
  } catch (e) {
    error.value = e.message
  }
}

function startEdit(note) {
  editingId.value = note.id
  title.value = note.title
  content.value = note.content
}

function resetForm() {
  editingId.value = null
  title.value = ''
  content.value = ''
}

onMounted(loadNotes)
</script>

<template>
  <main class="app">
    <h1>Notes</h1>

    <form class="note-form" @submit.prevent="saveNote">
      <input v-model="title" placeholder="Title (optional)" />
      <textarea v-model="content" placeholder="Write a note..." rows="4"></textarea>
      <div class="actions">
        <button type="submit">{{ editingId === null ? 'Add note' : 'Save changes' }}</button>
        <button v-if="editingId !== null" type="button" class="secondary" @click="resetForm">Cancel</button>
      </div>
    </form>

    <p v-if="error" class="error">{{ error }}</p>
    <p v-if="loading">Loading...</p>
    <p v-else-if="notes.length === 0">No notes yet.</p>

    <ul class="note-list">
      <li v-for="note in notes" :key="note.id" class="note">
        <h2>{{ note.title || 'Untitled' }}</h2>
        <p>{{ note.content }}</p>
        <small class="time">Updated {{ new Date(note.updatedAt).toLocaleString([], { dateStyle: 'medium', timeStyle: 'short' }) }}</small>
        <div class="actions">
          <button class="secondary" @click="startEdit(note)">Edit</button>
          <button class="danger" @click="deleteNote(note)">Delete</button>
        </div>
      </li>
    </ul>
  </main>
</template>

<style>
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; background: #f5f5f5; color: #222; }
.app { max-width: 720px; margin: 0 auto; padding: 1.5rem 1rem; }
h1 { margin-top: 0; }
.note-form { display: flex; flex-direction: column; gap: 0.5rem; margin-bottom: 1.5rem; }
input, textarea { width: 100%; padding: 0.6rem; font: inherit; border: 1px solid #ccc; border-radius: 6px; }
.actions { display: flex; gap: 0.5rem; flex-wrap: wrap; }
button { padding: 0.5rem 1rem; font: inherit; border: none; border-radius: 6px; cursor: pointer; background: #2563eb; color: white; }
button.secondary { background: #e5e7eb; color: #222; }
button.danger { background: #dc2626; }
.error { color: #dc2626; }
.note-list { list-style: none; padding: 0; display: grid; gap: 0.75rem; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); }
.note { background: white; padding: 1rem; border-radius: 8px; box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1); }
.note h2 { font-size: 1.1rem; margin: 0 0 0.5rem; }
.note p { white-space: pre-wrap; overflow-wrap: anywhere; margin: 0 0 0.75rem; }
.time { display: block; font-size: 0.8rem; color: #6b7280; white-space: nowrap; margin-bottom: 0.75rem; }
</style>
