<script setup>
import { ref, onMounted, watch } from 'vue'

const STORAGE_KEY = 'spark_ideas'

const loadIdeas = () => {
  const stored = localStorage.getItem(STORAGE_KEY)
  return stored ? JSON.parse(stored) : []
}

const saveIdeas = (ideas) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(ideas))
}

const ideas = ref(loadIdeas())
const newIdea = ref('')
const showAddForm = ref(false)

const addIdea = () => {
  if (newIdea.value.trim()) {
    const newIdeaObj = {
      id: Date.now(),
      text: newIdea.value,
      createdAt: new Date().toISOString()
    }
    ideas.value.push(newIdeaObj)
    newIdea.value = ''
    showAddForm.value = false
    saveIdeas(ideas.value)
  }
}

const deleteIdea = (id) => {
  ideas.value = ideas.value.filter(idea => idea.id !== id)
  saveIdeas(ideas.value)
}

onMounted(() => {
  ideas.value = loadIdeas()
})

watch(ideas, (newIdeas) => {
  saveIdeas(newIdeas)
}, { deep: true })
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <h1>灵感记录器</h1>
      <button class="add-btn" @click="showAddForm = true">添加灵感</button>
    </header>
    
    <div v-if="showAddForm" class="add-form-overlay">
      <div class="add-form-container">
        <div class="add-form-header">
          <h3>添加新灵感</h3>
          <button class="close-btn" @click="showAddForm = false">×</button>
        </div>
        <div class="add-form-content">
          <textarea 
            v-model="newIdea" 
            placeholder="输入你的灵感..."
            rows="5"
          ></textarea>
          <div class="add-form-actions">
            <button class="cancel-btn" @click="showAddForm = false">取消</button>
            <button class="save-btn" @click="addIdea">保存</button>
          </div>
        </div>
      </div>
    </div>
    
    <main class="ideas-container">
      <h2>我的灵感</h2>
      <div v-if="ideas.length === 0" class="no-ideas">
        还没有记录任何灵感，开始添加吧！
      </div>
      <div class="ideas-grid">
        <div 
          v-for="idea in ideas" 
          :key="idea.id" 
          class="idea-card"
        >
          <div class="idea-card-content">{{ idea.text }}</div>
          <div class="idea-card-meta">
            <span class="idea-card-date">{{ new Date(idea.createdAt).toLocaleString() }}</span>
            <button class="delete-btn" @click="deleteIdea(idea.id)">删除</button>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: #f5f7fa;
  color: #333;
}

.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  min-height: 100vh;
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding: 20px 0;
  border-bottom: 1px solid #e0e0e0;
}

.app-header h1 {
  margin: 0;
  font-size: 28px;
  font-weight: 600;
  color: #2c3e50;
}

.add-btn {
  background: #42b883;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
}

.add-btn:hover {
  background: #3aa876;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(66, 184, 131, 0.3);
}

.add-form-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.2s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.add-form-container {
  background: white;
  border-radius: 12px;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: slideUp 0.3s ease-out;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.add-form-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  border-bottom: 1px solid #e0e0e0;
}

.add-form-header h3 {
  margin: 0;
  font-size: 20px;
  font-weight: 600;
  color: #2c3e50;
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #999;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.2s ease;
}

.close-btn:hover {
  background: #f5f5f5;
  color: #333;
}

.add-form-content {
  padding: 24px;
}

.add-form-content textarea {
  width: 100%;
  padding: 16px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 16px;
  font-family: inherit;
  resize: vertical;
  min-height: 120px;
  line-height: 1.5;
  transition: border-color 0.2s ease;
}

.add-form-content textarea:focus {
  outline: none;
  border-color: #42b883;
  box-shadow: 0 0 0 3px rgba(66, 184, 131, 0.1);
}

.add-form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 16px;
}

.cancel-btn {
  background: white;
  color: #666;
  border: 1px solid #e0e0e0;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s ease;
}

.cancel-btn:hover {
  background: #f5f5f5;
  border-color: #d0d0d0;
}

.save-btn {
  background: #42b883;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s ease;
}

.save-btn:hover {
  background: #3aa876;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(66, 184, 131, 0.3);
}

.ideas-container {
  padding: 20px 0;
}

.ideas-container h2 {
  margin: 0 0 20px 0;
  font-size: 20px;
  color: #34495e;
  font-weight: 600;
}

.no-ideas {
  text-align: center;
  color: #95a5a6;
  padding: 60px 20px;
  font-size: 16px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0.1);
}

.ideas-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin: 0;
}

.idea-card {
  background: white;
  border-radius: 12px;
  padding: 24px;
  width: calc(33.333% - 14px);
  min-width: 280px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  transition: all 0.3s ease;
}

.idea-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.idea-card-content {
  font-size: 16px;
  line-height: 1.6;
  color: #2c3e50;
  margin-bottom: 16px;
  word-break: break-word;
}

.idea-card-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 12px;
  color: #7f8c8d;
  border-top: 1px solid #f0f0f0;
  padding-top: 16px;
}

.idea-card-date {
  color: #95a5a6;
}

.delete-btn {
  background: #ff6b6b;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  transition: all 0.2s ease;
}

.delete-btn:hover {
  background: #ee5253;
}
</style>
