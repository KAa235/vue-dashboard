<template>
  <div class="tasks-page">
    <!-- 顶部标题和统计 -->
    <div class="page-header">
      <h1 class="title">任务看板</h1>

      <!-- 进度条 -->
      <div class="progress-bar-container">
        <div class="progress-bar">
          <div
            class="progress-bar__segment progress-bar__todo"
            :style="{ width: progress.todoPercentage + '%' }"
          ></div>
          <div
            class="progress-bar__segment progress-bar__in-progress"
            :style="{ width: progress.inProgressPercentage + '%' }"
          ></div>
          <div
            class="progress-bar__segment progress-bar__done"
            :style="{ width: progress.donePercentage + '%' }"
          ></div>
        </div>
        <div class="progress-stats">
          <span class="progress-stat todo-stat">待处理: {{ progress.todoCount }}</span>
          <span class="progress-stat in-progress-stat">进行中: {{ progress.inProgressCount }}</span>
          <span class="progress-stat done-stat">已完成: {{ progress.doneCount }}</span>
        </div>
      </div>
    </div>

    <!-- 看板布局 -->
    <div class="kanban-board">
      <!-- 待处理列 -->
      <div class="kanban-column">
        <div class="column-header">
          <h2 class="column-title">待处理</h2>
          <span class="task-count">{{ tasks.filter(task => task.status === 'todo').length }}</span>
        </div>

        <!-- 快速添加任务 -->
        <div class="add-task-form">
          <input
            type="text"
            class="add-task-input"
            placeholder="添加新任务..."
            v-model="newTaskTitle"
            @keyup.enter="addTask"
          >
          <select v-model="newTaskPriority" class="priority-select">
            <option value="medium">Medium</option>
            <option value="high">High</option>
            <option value="low">Low</option>
          </select>
          <button class="add-task-btn" @click="addTask">
            <i class="mdi mdi-plus"></i>
          </button>
        </div>

        <div class="tasks-list">
          <div 
            v-for="task in tasks.filter(task => task.status === 'todo')"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span class="task-priority" :class="'priority-' + task.priority">
                {{ task.priority.charAt(0).toUpperCase() + task.priority.slice(1) }}
              </span>
              <button 
                class="task-action-btn" 
                :class="'action-' + task.status"
                @click="moveTaskToNext(task.id)"
              >
                <i class="mdi mdi-chevron-right"></i>
              </button>
            </div>
            <h3 class="task-title">{{ task.title }}</h3>
            <div class="task-meta">
              <span class="task-date">{{ formatDate(task.createdAt) }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- 进行中列 -->
      <div class="kanban-column">
        <div class="column-header">
          <h2 class="column-title">进行中</h2>
          <span class="task-count">
            {{ tasks.filter(task => task.status === 'in-progress').length }}
          </span>
        </div>
        <div class="tasks-list">
          <div 
            v-for="task in tasks.filter(task => task.status === 'in-progress')"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span class="task-priority" :class="'priority-' + task.priority">{{ task.priority.charAt(0).toUpperCase() + task.priority.slice(1) }}</span>
              <button 
                class="task-action-btn" 
                :class="'action-' + task.status"
                @click="moveTaskToNext(task.id)"
              >
                <i class="mdi mdi-chevron-right"></i>
              </button>
            </div>
            <h3 class="task-title">{{ task.title }}</h3>
            <div class="task-meta">
              <span class="task-date">{{ formatDate(task.createdAt) }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- 已完成列 -->
      <div class="kanban-column">
        <div class="column-header">
          <h2 class="column-title">已完成</h2>
          <span class="task-count">{{ tasks.filter(task => task.status === 'done').length }}</span>
        </div>
        <div class="tasks-list">
          <div 
            v-for="task in tasks.filter(task => task.status === 'done')"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span class="task-priority" :class="'priority-' + task.priority">{{ task.priority.charAt(0).toUpperCase() + task.priority.slice(1) }}</span>
              <button 
                class="task-action-btn" 
                :class="'action-' + task.status"
                @click="deleteTask(task.id)"
              >
                <i class="mdi mdi-delete"></i>
              </button>
            </div>
            <h3 class="task-title">{{ task.title }}</h3>
            <div class="task-meta">
              <span class="task-date">{{ formatDate(task.createdAt) }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import {
  Component, Vue, Watch, Prop,
} from 'vue-property-decorator';
import { CreateElement } from 'vue';

// 定义任务类型
interface Task {
  id: string;
  title: string;
  priority: 'high' | 'medium' | 'low';
  status: 'todo' | 'in-progress' | 'done';
  createdAt: string;
}

@Component({
  components: {},
})
export default class Tasks extends Vue {
  tasks: Task[] = [
    {
      id: '1',
      title: '设计新的用户界面',
      priority: 'high',
      status: 'todo',
      createdAt: new Date('2024-01-15T10:30:00').toISOString(),
    },
    {
      id: '2',
      title: '修复登录页面的bug',
      priority: 'high',
      status: 'todo',
      createdAt: new Date('2024-01-15T14:45:00').toISOString(),
    },
    {
      id: '3',
      title: '编写API文档',
      priority: 'medium',
      status: 'in-progress',
      createdAt: new Date('2024-01-14T09:00:00').toISOString(),
    },
    {
      id: '4',
      title: '优化数据库查询性能',
      priority: 'medium',
      status: 'in-progress',
      createdAt: new Date('2024-01-14T11:20:00').toISOString(),
    },
    {
      id: '5',
      title: '更新用户手册',
      priority: 'low',
      status: 'done',
      createdAt: new Date('2024-01-13T16:15:00').toISOString(),
    },
    {
      id: '6',
      title: '添加项目图标',
      priority: 'low',
      status: 'done',
      createdAt: new Date('2024-01-12T13:50:00').toISOString(),
    },
  ];

  newTaskTitle = '';

  newTaskPriority: 'high' | 'medium' | 'low' = 'medium';

  formatDate(dateString: string) {
    // 空的this调用以满足ESLint规则
    this; 
    const date = new Date(dateString);
    return date.toLocaleDateString('zh-CN', {
      year: 'numeric',
      month: 'short',
      day: 'numeric',
      hour: '2-digit',
      minute: '2-digit',
    });
  }

  get progress() {
    const total = this.tasks.length;
    const todoCount = this.tasks.filter((task) => task.status === 'todo').length;
    const inProgressCount = this.tasks.filter((task) => task.status === 'in-progress').length;
    const doneCount = this.tasks.filter((task) => task.status === 'done').length;

    return {
      todoCount,
      inProgressCount,
      doneCount,
      todoPercentage: total > 0 ? Math.round((todoCount / total) * 100) : 0,
      inProgressPercentage: total > 0 ? Math.round((inProgressCount / total) * 100) : 0,
      donePercentage: total > 0 ? Math.round((doneCount / total) * 100) : 0,
    };
  }

  addTask() {
    if (this.newTaskTitle.trim()) {
      const newTask: Task = {
        id: Date.now().toString(),
        title: this.newTaskTitle.trim(),
        priority: this.newTaskPriority,
        status: 'todo',
        createdAt: new Date().toISOString(),
      };
      this.tasks.unshift(newTask);
      this.newTaskTitle = '';
      this.newTaskPriority = 'medium';
    }
  }

  moveTaskToNext(taskId: string) {
    const task = this.tasks.find((t) => t.id === taskId);
    if (task) {
      if (task.status === 'todo') {
        task.status = 'in-progress';
      } else if (task.status === 'in-progress') {
        task.status = 'done';
      }
    }
  }

  deleteTask(taskId: string) {
    if (window.confirm('确定要删除这个任务吗？')) {
      const index = this.tasks.findIndex((t) => t.id === taskId);
      if (index !== -1) {
        this.tasks.splice(index, 1);
      }
    }
  }
}
</script>

<style scoped>
.tasks-page {
  padding: 20px;
  background-color: #f8f8f8;
  min-height: 100vh;
}

.page-header {
  margin-bottom: 20px;
}

.title {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 15px;
  color: #363636;
}

/* 进度条样式 */
.progress-bar-container {
  margin-bottom: 25px;
}

.progress-bar {
  height: 12px;
  background-color: #e0e0e0;
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 8px;
}

.progress-bar__segment {
  height: 100%;
  transition: width 0.3s ease;
}

.progress-bar__todo {
  background-color: #ff6b6b;
}

.progress-bar__in-progress {
  background-color: #ffd93d;
}

.progress-bar__done {
  background-color: #6bcf7f;
}

.progress-stats {
  display: flex;
  gap: 20px;
  font-size: 13px;
  color: #666;
}

.progress-stat {
  display: flex;
  align-items: center;
  gap: 5px;
}

.todo-stat::before {
  content: '';
  width: 10px;
  height: 10px;
  background-color: #ff6b6b;
  border-radius: 50%;
}

.in-progress-stat::before {
  content: '';
  width: 10px;
  height: 10px;
  background-color: #ffd93d;
  border-radius: 50%;
}

.done-stat::before {
  content: '';
  width: 10px;
  height: 10px;
  background-color: #6bcf7f;
  border-radius: 50%;
}

/* 看板布局 */
.kanban-board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.kanban-column {
  background-color: #f0f0f0;
  border-radius: 8px;
  padding: 15px;
  min-height: 500px;
}

.column-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 2px solid #e0e0e0;
}

.column-title {
  font-size: 18px;
  font-weight: bold;
  color: #363636;
}

.task-count {
  background-color: #6bcf7f;
  color: white;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 13px;
  font-weight: bold;
}

/* 快速添加任务 */
.add-task-form {
  display: flex;
  gap: 8px;
  margin-bottom: 15px;
  background-color: white;
  padding: 10px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.add-task-input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  font-size: 14px;
}

.add-task-input:focus {
  outline: none;
  border-color: #44b783;
}

.priority-select {
  padding: 8px 12px;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
}

.add-task-btn {
  padding: 8px 12px;
  background-color: #44b783;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.add-task-btn:hover {
  background-color: #3a9f6e;
}

/* 任务列表 */
.tasks-list {
  min-height: 200px;
}

/* 任务卡片样式 */
task-card {
  margin-bottom: 10px;
}

.task-card {
  background-color: white;
  border-radius: 8px;
  padding: 15px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s, box-shadow 0.2s;
}

.task-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.task-priority {
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: bold;
}

.priority-high {
  background-color: #ff6b6b;
  color: white;
}

.priority-medium {
  background-color: #ffd93d;
  color: #363636;
}

.priority-low {
  background-color: #6db6ff;
  color: white;
}

.task-action-btn {
  padding: 6px 10px;
  background-color: #e0e0e0;
  color: #666;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.action-todo:hover,
.action-in-progress:hover {
  background-color: #44b783;
  color: white;
}

.action-done:hover {
  background-color: #ff6b6b;
  color: white;
}

.task-title {
  font-size: 15px;
  font-weight: 600;
  color: #363636;
  margin-bottom: 8px;
}

.task-meta {
  font-size: 12px;
  color: #999;
}

.task-date {
  display: block;
}
</style>
