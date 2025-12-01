<script setup lang="ts">
import { ref } from 'vue'
import UserCard from '@/components/UserCard.vue'

// Інтерфейс для типізації контакту
interface Contact {
  username: string
  isActive: boolean
}

// Список контактів
const contacts = ref<Contact[]>([
  { username: 'Student_1', isActive: true },
  { username: 'Student_2', isActive: false }
])

// Форма для додавання нового контакту
const newContactName = ref<string>('')
const newContactActive = ref<boolean>(true)

// Функція для додавання контакту
const addContact = () => {
  if (newContactName.value.trim()) {
    contacts.value.push({
      username: newContactName.value,
      isActive: newContactActive.value
    })
    // Очищуємо форму
    newContactName.value = ''
    newContactActive.value = true
  }
}

// Функція для видалення контакту
const removeContact = (index: number) => {
  contacts.value.splice(index, 1)
}

// Функція для переключення статусу контакту
const toggleStatus = (index: number) => {
  if (contacts.value[index]) {
    contacts.value[index].isActive = !contacts.value[index].isActive
  }
}
</script>

<template>
  <div class="contact-page">
    <h1>Сторінка контактів</h1>
    <p>Керуйте вашими контактами - додавайте, видаляйте та змінюйте статус!</p>

    <!-- Форма для додавання нового контакту -->
    <section class="add-contact-form">
      <h2>Додати новий контакт</h2>
      <div class="form-group">
        <label for="contact-name">Ім'я контакту:</label>
        <input
          id="contact-name"
          v-model="newContactName"
          type="text"
          placeholder="Введіть ім'я контакту"
          @keyup.enter="addContact"
        />
      </div>

      <div class="form-group">
        <label for="contact-active">
          <input
            id="contact-active"
            v-model="newContactActive"
            type="checkbox"
          />
          Активний контакт
        </label>
      </div>

      <button @click="addContact" class="btn btn-primary">Додати контакт</button>
    </section>

    <!-- Список контактів -->
    <section class="contacts-list">
      <h2>Мої контакти ({{ contacts.length }})</h2>
      
      <div v-if="contacts.length === 0" class="empty-message">
        <p>Немає контактів. Додайте свій перший контакт!</p>
      </div>

      <div v-else class="contacts-container">
        <div v-for="(contact, index) in contacts" :key="index" class="contact-item">
          <UserCard :username="contact.username" :isActive="contact.isActive" />
          
          <div class="contact-actions">
            <button
              @click="toggleStatus(index)"
              :class="['btn', contact.isActive ? 'btn-success' : 'btn-warning']"
            >
              {{ contact.isActive ? 'В мережі' : 'Офлайн' }}
            </button>
            <button @click="removeContact(index)" class="btn btn-danger">
              Видалити
            </button>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.contact-page {
  padding: 20px;
  max-width: 800px;
  margin: 0 auto;
}

h1 {
  color: var(--color-heading);
  margin-bottom: 10px;
}

h2 {
  color: var(--color-text);
  font-size: 1.3em;
  margin-top: 30px;
  margin-bottom: 15px;
}

p {
  color: var(--color-text);
  margin-bottom: 20px;
}

/* Форма для додавання контакту */
.add-contact-form {
  background: var(--color-background-soft);
  padding: 20px;
  border-radius: 8px;
  border: 1px solid var(--color-border);
  margin-bottom: 30px;
  transition: background-color 0.5s, border-color 0.5s;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  color: var(--color-text);
  font-weight: 500;
}

.form-group input[type='text'] {
  width: 100%;
  padding: 10px;
  border: 1px solid var(--color-border);
  border-radius: 4px;
  font-size: 1em;
  box-sizing: border-box;
  background-color: var(--color-background);
  color: var(--color-text);
  transition: border-color 0.3s, background-color 0.3s, color 0.3s;
}

.form-group input[type='text']:focus {
  outline: none;
  border-color: #42b983;
  box-shadow: 0 0 5px rgba(66, 185, 131, 0.3);
}

.form-group input[type='checkbox'] {
  margin-right: 8px;
  cursor: pointer;
  accent-color: #42b983;
}

/* Кнопки */
.btn {
  padding: 10px 15px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.95em;
  transition: all 0.3s ease;
  margin-right: 8px;
  font-weight: 500;
}

.btn-primary {
  background-color: #42b983;
  color: white;
}

.btn-primary:hover {
  background-color: #359970;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.btn-primary:active {
  transform: translateY(0);
}

.btn-success {
  background-color: #52c41a;
  color: white;
}

.btn-success:hover {
  background-color: #45a512;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.15);
}

.btn-warning {
  background-color: #faad14;
  color: white;
}

.btn-warning:hover {
  background-color: #e09600;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.15);
}

.btn-danger {
  background-color: #ff4d4f;
  color: white;
}

.btn-danger:hover {
  background-color: #ff7875;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.15);
}

/* Список контактів */
.contacts-list {
  background: var(--color-background-soft);
  padding: 20px;
  border-radius: 8px;
  border: 1px solid var(--color-border);
  transition: background-color 0.5s, border-color 0.5s;
}

.empty-message {
  text-align: center;
  padding: 40px 20px;
  color: var(--color-text);
  opacity: 0.7;
}

.contacts-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.contact-item {
  background: var(--color-background);
  padding: 15px;
  border-radius: 6px;
  border-left: 4px solid #42b983;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 4px var(--color-border);
  transition: background-color 0.3s, box-shadow 0.3s;
}

.contact-item:hover {
  box-shadow: 0 4px 8px var(--color-border-hover);
}

.contact-actions {
  display: flex;
  gap: 8px;
  margin-left: 20px;
  white-space: nowrap;
}

/* Адаптивність */
@media (max-width: 600px) {
  .contact-item {
    flex-direction: column;
    align-items: flex-start;
  }

  .contact-actions {
    margin-left: 0;
    margin-top: 10px;
    width: 100%;
  }

  .btn {
    flex: 1;
    margin-right: 5px;
  }

  .btn:last-child {
    margin-right: 0;
  }
}

/* Темна тема - додаткові стилі */
@media (prefers-color-scheme: dark) {
  .btn-primary:hover {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.4);
  }

  .btn-success:hover,
  .btn-warning:hover,
  .btn-danger:hover {
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
  }

  .contact-item:hover {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  }
}
</style>
