<template>
  <div class="task-board">
    <!-- 顶部统计区域 -->
    <div class="stats-section">
      <h1 class="page-title">任务看板</h1>
      <div class="progress-container">
        <div class="progress-bar">
          <div
            class="progress-segment todo"
            :style="{ width: todoPercentage + '%' }"
          ></div>
          <div
            class="progress-segment in-progress"
            :style="{ width: inProgressPercentage + '%' }"
          ></div>
          <div
            class="progress-segment done"
            :style="{ width: donePercentage + '%' }"
          ></div>
        </div>
        <div class="progress-stats">
          <span>待处理: {{ todoCount }} ({{ todoPercentage }}%)</span>
          <span>进行中: {{ inProgressCount }} ({{ inProgressPercentage }}%)</span>
          <span>已完成: {{ doneCount }} ({{ donePercentage }}%)</span>
        </div>
      </div>
    </div>

    <!-- 快速添加任务 -->
    <div class="add-task-section">
      <div class="add-task-form">
        <input
          v-model="newTaskTitle"
          type="text"
          placeholder="输入任务标题..."
          @keyup.enter="addNewTask"
          class="task-input"
        />
        <select v-model="newTaskPriority" class="priority-select">
          <option value="low">Low</option>
          <option value="medium">Medium</option>
          <option value="high">High</option>
        </select>
        <button @click="addNewTask" class="add-btn">添加任务</button>
      </div>
    </div>

    <!-- 看板三列布局 -->
    <div class="board-columns">
      <!-- 待处理列 -->
      <div class="column">
        <div class="column-header">
          <h2>待处理</h2>
          <span class="task-count">{{ todoCount }}</span>
        </div>
        <div class="task-list">
          <div
            v-for="task in todoTasks"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span :class="['priority-tag', task.priority]">{{ task.priority }}</span>
              <button
                @click="moveTask(task, 'inProgress')"
                class="action-btn move-btn"
                title="移动到进行中"
              >
                <i class="mdi mdi-24px mdi-arrow-right"></i>
              </button>
            </div>
            <h3 class="task-title">{{ task.title }}</h3>
            <div class="task-meta">
              <span class="create-time">{{ task.createTime }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- 进行中列 -->
      <div class="column">
        <div class="column-header">
          <h2>进行中</h2>
          <span class="task-count">{{ inProgressCount }}</span>
        </div>
        <div class="task-list">
          <div
            v-for="task in inProgressTasks"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span :class="['priority-tag', task.priority]">{{ task.priority }}</span>
              <button
                @click="moveTask(task, 'done')"
                class="action-btn move-btn"
                title="移动到已完成"
              >
                <i class="mdi mdi-24px mdi-arrow-right"></i>
              </button>
            </div>
            <h3 class="task-title">{{ task.title }}</h3>
            <div class="task-meta">
              <span class="create-time">{{ task.createTime }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- 已完成列 -->
      <div class="column">
        <div class="column-header">
          <h2>已完成</h2>
          <span class="task-count">{{ doneCount }}</span>
        </div>
        <div class="task-list">
          <div
            v-for="task in doneTasks"
            :key="task.id"
            class="task-card"
          >
            <div class="task-header">
              <span :class="['priority-tag', task.priority]">{{ task.priority }}</span>
              <button
                @click="deleteTask(task)"
                class="action-btn delete-btn"
                title="删除任务"
              >
                <i class="mdi mdi-24px mdi-delete"></i>
              </button>
            </div>
            <h3 class="task-title">{{ task.title }}</h3>
            <div class="task-meta">
              <span class="create-time">{{ task.createTime }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { Component, Vue } from 'vue-property-decorator';

interface Task {
  id: number;
  title: string;
  priority: 'low' | 'medium' | 'high';
  status: 'todo' | 'inProgress' | 'done';
  createTime: string;
}

@Component({
  name: 'Tasks',
})
export default class Tasks extends Vue {
  tasks: Task[] = [
    {
      id: 1,
      title: '完成用户登录页面开发',
      priority: 'high',
      status: 'todo',
      createTime: '2024-05-20 09:30',
    },
    {
      id: 2,
      title: '优化API接口响应速度',
      priority: 'medium',
      status: 'todo',
      createTime: '2024-05-20 10:15',
    },
    {
      id: 3,
      title: '编写项目文档',
      priority: 'low',
      status: 'todo',
      createTime: '2024-05-20 14:20',
    },
    {
      id: 4,
      title: '修复移动端适配问题',
      priority: 'high',
      status: 'inProgress',
      createTime: '2024-05-19 16:45',
    },
    {
      id: 5,
      title: '添加单元测试用例',
      priority: 'medium',
      status: 'inProgress',
      createTime: '2024-05-19 11:00',
    },
    {
      id: 6,
      title: '完成项目部署',
      priority: 'high',
      status: 'done',
      createTime: '2024-05-18 15:30',
    },
  ];

  newTaskTitle = '';

  newTaskPriority: 'low' | 'medium' | 'high' = 'medium';

  get todoTasks(): Task[] {
    return this.tasks.filter((task) => task.status === 'todo');
  }

  get inProgressTasks(): Task[] {
    return this.tasks.filter((task) => task.status === 'inProgress');
  }

  get doneTasks(): Task[] {
    return this.tasks.filter((task) => task.status === 'done');
  }

  get todoCount(): number {
    return this.todoTasks.length;
  }

  get inProgressCount(): number {
    return this.inProgressTasks.length;
  }

  get doneCount(): number {
    return this.doneTasks.length;
  }

  get totalTasks(): number {
    return this.tasks.length;
  }

  get todoPercentage(): number {
    return this.totalTasks > 0 ? Math.round((this.todoCount / this.totalTasks) * 100) : 0;
  }

  get inProgressPercentage(): number {
    return this.totalTasks > 0 ? Math.round((this.inProgressCount / this.totalTasks) * 100) : 0;
  }

  get donePercentage(): number {
    return this.totalTasks > 0 ? Math.round((this.doneCount / this.totalTasks) * 100) : 0;
  }

  addNewTask(): void {
    if (!this.newTaskTitle.trim()) return;

    const newTask: Task = {
      id: Date.now(),
      title: this.newTaskTitle.trim(),
      priority: this.newTaskPriority,
      status: 'todo',
      createTime: new Date().toLocaleString('zh-CN', {
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit',
      }),
    };

    this.tasks.unshift(newTask);
    this.newTaskTitle = '';
  }

  moveTask(task: Task, newStatus: 'todo' | 'inProgress' | 'done'): void {
    const taskIndex = this.tasks.findIndex((t) => t.id === task.id);
    if (taskIndex !== -1) {
      // 使用splice确保Vue可以检测到数组更新
      const updatedTask = { ...this.tasks[taskIndex], status: newStatus };
      this.tasks.splice(taskIndex, 1, updatedTask);
    }
  }

  deleteTask(task: Task): void {
    // 使用Vue的$confirm替代全局confirm
    // eslint-disable-next-line no-alert
    if (window.confirm('确定要删除这个任务吗？')) {
      const index = this.tasks.findIndex((t) => t.id === task.id);
      if (index !== -1) {
        this.tasks.splice(index, 1);
      }
    }
  }
}
</script>

<style scoped>
.task-board {
  padding: 20px 0;
}

.stats-section {
  margin-bottom: 30px;
}

.page-title {
  font-size: 28px;
  font-weight: 600;
  color: #333;
  margin-bottom: 20px;
}

.progress-container {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.progress-bar {
  height: 8px;
  background: #f0f0f0;
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 15px;
  display: flex;
}

.progress-segment {
  height: 100%;
  transition: width 0.3s ease;
}

.progress-segment.todo {
  background: #ff4757;
}

.progress-segment.in-progress {
  background: #ffa502;
}

.progress-segment.done {
  background: #2ed573;
}

.progress-stats {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  font-size: 14px;
  color: #666;
}

.add-task-section {
  margin-bottom: 30px;
}

.add-task-form {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  align-items: center;
}

.task-input {
  flex: 1;
  min-width: 250px;
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s ease;
}

.task-input:focus {
  border-color: #44b783;
}

.priority-select {
  padding: 12px 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  background: white;
  outline: none;
  cursor: pointer;
}

.add-btn {
  padding: 12px 24px;
  background: #44b783;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.add-btn:hover {
  background: #369b6a;
}

.board-columns {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.column {
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  overflow: hidden;
}

.column-header {
  padding: 16px 20px;
  background: #f8f9fa;
  border-bottom: 1px solid #eee;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.column-header h2 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.task-count {
  background: #e9ecef;
  color: #495057;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
}

.task-list {
  padding: 15px;
  min-height: 400px;
}

.task-card {
  background: white;
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  transition: all 0.2s ease;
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

.priority-tag {
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
  color: white;
  text-transform: uppercase;
}

.priority-tag.high {
  background: #ff4757;
}

.priority-tag.medium {
  background: #ffa502;
}

.priority-tag.low {
  background: #3742fa;
}

.action-btn {
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  transition: background-color 0.2s ease;
  color: #666;
}

.action-btn:hover {
  background: #f0f0f0;
}

.move-btn:hover {
  color: #44b783;
}

.delete-btn:hover {
  color: #ff4757;
}

.task-title {
  margin: 0 0 10px 0;
  font-size: 15px;
  font-weight: 500;
  color: #333;
  line-height: 1.4;
}

.task-meta {
  font-size: 12px;
  color: #999;
}

@media (max-width: 1024px) {
  .board-columns {
    grid-template-columns: 1fr;
  }
}
</style>
