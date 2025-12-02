<template>
  <div class="tasks-dashboard">
    <!-- 顶部统计 -->
    <div class="stats-section">
      <h1 class="page-title">任务看板</h1>
      <div class="progress-bars">
        <div class="progress-item">
          <div class="progress-label">
            <span>待处理</span>
            <span>{{ todoPercentage }}%</span>
          </div>
          <div class="progress-bar">
            <div class="progress-fill todo" :style="{ width: todoPercentage + '%' }"></div>
          </div>
        </div>
        <div class="progress-item">
          <div class="progress-label">
            <span>进行中</span>
            <span>{{ inProgressPercentage }}%</span>
          </div>
          <div class="progress-bar">
            <div class="progress-fill in-progress" :style="{ width: inProgressPercentage + '%' }"></div>
          </div>
        </div>
        <div class="progress-item">
          <div class="progress-label">
            <span>已完成</span>
            <span>{{ donePercentage }}%</span>
          </div>
          <div class="progress-bar">
            <div class="progress-fill done" :style="{ width: donePercentage + '%' }"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- 看板三列布局 -->
    <div class="board">
      <!-- 待处理列 -->
      <div class="column">
        <div class="column-header">
          <h2>待处理</h2>
          <span class="count">{{ todoCount }}</span>
        </div>

        <!-- 快速添加任务 -->
        <div class="add-task">
          <input
            v-model="newTaskTitle"
            placeholder="添加新任务..."
            @keyup.enter="addTask"
          />
          <select v-model="newTaskPriority">
            <option value="low">低</option>
            <option value="medium">中</option>
            <option value="high">高</option>
          </select>
          <button @click="addTask">添加</button>
        </div>

        <!-- 任务列表 -->
        <div class="tasks-list">
          <div
            v-for="task in todoTasks"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span :class="['priority', 'priority-' + task.priority]">{{ getPriorityText(task.priority) }}</span>
            </div>
            <div class="task-content">
              <h3>{{ task.title }}</h3>
              <p class="create-time">{{ formatTime(task.createTime) }}</p>
            </div>
            <div class="task-actions">
              <button @click="moveTask(task.id, 'in-progress')" class="action-btn move">
                <i class="mdi mdi-chevron-right"></i>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 进行中列 -->
      <div class="column">
        <div class="column-header">
          <h2>进行中</h2>
          <span class="count">{{ inProgressCount }}</span>
        </div>
        <div class="tasks-list">
          <div
            v-for="task in inProgressTasks"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span :class="['priority', 'priority-' + task.priority]">{{ getPriorityText(task.priority) }}</span>
            </div>
            <div class="task-content">
              <h3>{{ task.title }}</h3>
              <p class="create-time">{{ formatTime(task.createTime) }}</p>
            </div>
            <div class="task-actions">
              <button @click="moveTask(task.id, 'done')" class="action-btn move">
                <i class="mdi mdi-chevron-right"></i>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 已完成列 -->
      <div class="column">
        <div class="column-header">
          <h2>已完成</h2>
          <span class="count">{{ doneCount }}</span>
        </div>
        <div class="tasks-list">
          <div
            v-for="task in doneTasks"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span :class="['priority', 'priority-' + task.priority]">{{ getPriorityText(task.priority) }}</span>
            </div>
            <div class="task-content">
              <h3>{{ task.title }}</h3>
              <p class="create-time">{{ formatTime(task.createTime) }}</p>
            </div>
            <div class="task-actions">
              <button @click="deleteTask(task.id)" class="action-btn delete">
                <i class="mdi mdi-delete"></i>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';
import Component from 'vue-class-component';

interface Task {
  id: number;
  title: string;
  priority: 'high' | 'medium' | 'low';
  status: 'todo' | 'in-progress' | 'done';
  createTime: Date;
}

@Component
export default class Tasks extends Vue {
  // 任务列表
  tasks: Task[] = [
    {
      id: 1, title: '设计新功能界面', priority: 'high', status: 'todo', createTime: new Date('2023-10-18T09:00:00'),
    },
    {
      id: 2, title: '修复用户登录bug', priority: 'medium', status: 'todo', createTime: new Date('2023-10-17T14:30:00'),
    },
    {
      id: 3, title: '优化数据库查询性能', priority: 'low', status: 'todo', createTime: new Date('2023-10-16T10:15:00'),
    },
    {
      id: 4, title: '开发API接口文档', priority: 'high', status: 'in-progress', createTime: new Date('2023-10-15T16:45:00'),
    },
    {
      id: 5, title: '实现用户权限管理', priority: 'medium', status: 'in-progress', createTime: new Date('2023-10-14T11:20:00'),
    },
    {
      id: 6, title: '完成单元测试', priority: 'low', status: 'done', createTime: new Date('2023-10-13T09:50:00'),
    },
  ];

  // 新任务输入
  newTaskTitle = '';

  newTaskPriority: 'high' | 'medium' | 'low' = 'medium';

  // 计算属性：按状态分类的任务
  get todoTasks(): Task[] {
    return this.tasks.filter((task) => task.status === 'todo');
  }

  get inProgressTasks(): Task[] {
    return this.tasks.filter((task) => task.status === 'in-progress');
  }

  get doneTasks(): Task[] {
    return this.tasks.filter((task) => task.status === 'done');
  }

  // 计算属性：各状态任务数量
  get todoCount(): number {
    return this.todoTasks.length;
  }

  get inProgressCount(): number {
    return this.inProgressTasks.length;
  }

  get doneCount(): number {
    return this.doneTasks.length;
  }

  get totalCount(): number {
    return this.tasks.length;
  }

  // 计算属性：各状态任务百分比
  get todoPercentage(): number {
    return this.totalCount > 0 ? Math.round((this.todoCount / this.totalCount) * 100) : 0;
  }

  get inProgressPercentage(): number {
    return this.totalCount > 0 ? Math.round((this.inProgressCount / this.totalCount) * 100) : 0;
  }

  get donePercentage(): number {
    return this.totalCount > 0 ? Math.round((this.doneCount / this.totalCount) * 100) : 0;
  }

  // 方法：添加新任务
  addTask(): void {
    if (this.newTaskTitle.trim() === '') return;

    const newTask: Task = {
      id: this.tasks.length > 0 ? Math.max(...this.tasks.map((t) => t.id)) + 1 : 1,
      title: this.newTaskTitle.trim(),
      priority: this.newTaskPriority,
      status: 'todo',
      createTime: new Date()
    };

    this.tasks.unshift(newTask);
    this.newTaskTitle = '';
    this.newTaskPriority = 'medium';
  }

  // 方法：移动任务状态
  moveTask(taskId: number, newStatus: 'todo' | 'in-progress' | 'done'): void {
    const taskIndex = this.tasks.findIndex((task) => task.id === taskId);
    if (taskIndex !== -1) {
      this.tasks[taskIndex].status = newStatus;
    }
  }

  // 方法：删除任务
  deleteTask(taskId: number): void {
    if (window.confirm('确定要删除这个任务吗？')) {
      this.tasks = this.tasks.filter((task) => task.id !== taskId);
    }
  }

  // 方法：获取优先级文本
  getPriorityText(priority: 'high' | 'medium' | 'low'): string {
    const priorityMap = {
      high: '高',
      medium: '中',
      low: '低'
    };
    return priorityMap[priority];
  }

  // 方法：格式化时间
  formatTime(date: Date): string {
    const d = new Date(date);
    const year = d.getFullYear();
    const month = String(d.getMonth() + 1).padStart(2, '0');
    const day = String(d.getDate()).padStart(2, '0');
    const hours = String(d.getHours()).padStart(2, '0');
    const minutes = String(d.getMinutes()).padStart(2, '0');
    return `${year}-${month}-${day} ${hours}:${minutes}`;
  }
}
</script>

<style scoped>
.tasks-dashboard {
  padding: 2rem;
}

/* 顶部统计 */
.stats-section {
  margin-bottom: 2rem;
}

.page-title {
  font-size: 2rem;
  margin-bottom: 1.5rem;
  color: #333;
}

.progress-bars {
  display: flex;
  gap: 2rem;
}

.progress-item {
  flex: 1;
}

.progress-label {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
  font-size: 0.9rem;
  color: #666;
}

.progress-bar {
  height: 8px;
  background-color: #f0f0f0;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  transition: width 0.3s ease;
}

.progress-fill.todo {
  background-color: #3498db;
}

.progress-fill.in-progress {
  background-color: #f1c40f;
}

.progress-fill.done {
  background-color: #2ecc71;
}

/* 看板布局 */
.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.column {
  background-color: #f8f8f8;
  border-radius: 10px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.column-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.column-header h2 {
  font-size: 1.2rem;
  color: #333;
}

.count {
  background-color: #3498db;
  color: white;
  padding: 0.2rem 0.5rem;
  border-radius: 12px;
  font-size: 0.8rem;
}

/* 快速添加任务 */
.add-task {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.add-task input {
  flex: 1;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.9rem;
}

.add-task select {
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.9rem;
}

.add-task button {
  padding: 0.5rem 1rem;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
}

.add-task button:hover {
  background-color: #2980b9;
}

/* 任务列表 */
.tasks-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.task-card {
  background-color: white;
  border-radius: 8px;
  padding: 1rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s ease;
}

.task-card:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.task-header {
  margin-bottom: 0.5rem;
}

.priority {
  padding: 0.2rem 0.5rem;
  border-radius: 12px;
  font-size: 0.75rem;
  color: white;
}

.priority-high {
  background-color: #e74c3c;
}

.priority-medium {
  background-color: #f1c40f;
  color: #333;
}

.priority-low {
  background-color: #3498db;
}

.task-content h3 {
  font-size: 1rem;
  color: #333;
  margin-bottom: 0.5rem;
}

.create-time {
  font-size: 0.8rem;
  color: #666;
}

.task-actions {
  margin-top: 1rem;
  display: flex;
  justify-content: flex-end;
}

.action-btn {
  width: 30px;
  height: 30px;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.9rem;
  transition: background-color 0.2s ease;
}

.action-btn.move {
  background-color: #3498db;
  color: white;
}

.action-btn.move:hover {
  background-color: #2980b9;
}

.action-btn.delete {
  background-color: #e74c3c;
  color: white;
}

.action-btn.delete:hover {
  background-color: #c0392b;
}

/* 响应式设计 */
@media (max-width: 1200px) {
  .board {
    grid-template-columns: 1fr;
  }

  .progress-bars {
    flex-direction: column;
  }
}
</style>
