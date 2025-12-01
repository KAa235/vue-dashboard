<template>
  <div class="dashboard-container">
    <!-- 顶部统计卡片区 -->
    <div class="stats-cards">
      <div class="stat-card" v-for="stat in stats" :key="stat.id">
        <div class="stat-header">
          <div class="stat-title">{{ stat.title }}</div>
          <div class="stat-icon">{{ stat.icon }}</div>
        </div>
        <div class="stat-value">{{ stat.value }}</div>
        <div class="stat-trend" :class="stat.trend > 0 ? 'trend-up' : 'trend-down'">
          {{ stat.trend > 0 ? '↑' : '↓' }} {{ Math.abs(stat.trend) }}% Since last month
        </div>
      </div>
    </div>

    <!-- 最近活动日志区 -->
    <div class="activities-panel">
      <div class="panel-header">
        <div class="panel-title">最近系统动态</div>
        <button class="refresh-btn" @click="refreshActivities" :disabled="isLoading">
          <span v-if="isLoading" class="loading-spinner">⏳</span>
          <span v-else>🔄</span> 刷新
        </button>
      </div>
      <div class="activities-list">
        <div class="activity-item" v-for="activity in activities" :key="activity.id">
          <div class="activity-time">{{ activity.time }}</div>
          <div class="activity-user">{{ activity.user }}</div>
          <div class="activity-content">{{ activity.content }}</div>
          <div class="activity-status">
            <span class="status-tag" :class="activity.status">{{ activity.statusText }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';
import Component from 'vue-class-component';

@Component({})
export default class Home extends Vue {
  // 统计数据
  stats = [
    { id: 1, title: '总收入', value: '¥128,450', trend: 12, icon: '💰' },
    { id: 2, title: '新用户', value: '2,450', trend: -5, icon: '👥' },
    { id: 3, title: '访问量', value: '15,680', trend: 8, icon: '📊' },
    { id: 4, title: '待办任务', value: '45', trend: 3, icon: '📝' }
  ];

  // 活动日志数据
  activities = [
    { id: 1, time: '10 mins ago', user: '张三', content: '提交了新的订单 #1024', status: 'success', statusText: '成功' },
    { id: 2, time: '25 mins ago', user: '李四', content: '更新了产品信息 #P001', status: 'warning', statusText: '待审核' },
    { id: 3, time: '1 hour ago', user: '王五', content: '删除了过期的促销活动', status: 'error', statusText: '失败' },
    { id: 4, time: '2 hours ago', user: '赵六', content: '创建了新的客户反馈记录', status: 'success', statusText: '成功' },
    { id: 5, time: '3 hours ago', user: '孙七', content: '修改了订单状态 #1023', status: 'warning', statusText: '处理中' }
  ];

  // 加载状态
  isLoading = false;

  // 刷新活动日志
  refreshActivities() {
    this.isLoading = true;
    
    // 模拟加载延迟
    setTimeout(() => {
      // 这里可以添加实际的API调用
      this.isLoading = false;
    }, 1000);
  }
}
</script>

<style scoped>
.dashboard-container {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

/* 统计卡片样式 */
.stats-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.stat-card {
  background-color: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
}

.stat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.stat-title {
  font-size: 14px;
  color: #666;
  font-weight: 500;
}

.stat-icon {
  font-size: 24px;
}

.stat-value {
  font-size: 28px;
  font-weight: 700;
  color: #333;
  margin-bottom: 10px;
}

.stat-trend {
  font-size: 12px;
  font-weight: 500;
}

.trend-up {
  color: #52c41a;
}

.trend-down {
  color: #ff4d4f;
}

/* 活动面板样式 */
.activities-panel {
  background-color: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 1px solid #f0f0f0;
}

.panel-title {
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.refresh-btn {
  display: flex;
  align-items: center;
  gap: 5px;
  padding: 8px 16px;
  background-color: #1890ff;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.refresh-btn:hover:not(:disabled) {
  background-color: #40a9ff;
}

.refresh-btn:disabled {
  background-color: #d9d9d9;
  cursor: not-allowed;
}

.loading-spinner {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

/* 活动列表样式 */
.activities-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.activity-item {
  display: grid;
  grid-template-columns: 100px 120px 1fr 80px;
  gap: 15px;
  align-items: center;
  padding: 15px 0;
  border-bottom: 1px solid #f5f5f5;
}

.activity-item:last-child {
  border-bottom: none;
}

.activity-time {
  font-size: 12px;
  color: #999;
}

.activity-user {
  font-size: 14px;
  font-weight: 500;
  color: #333;
}

.activity-content {
  font-size: 14px;
  color: #666;
  line-height: 1.5;
}

.activity-status {
  display: flex;
  justify-content: flex-end;
}

.status-tag {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
}

.status-tag.success {
  background-color: #f6ffed;
  color: #52c41a;
  border: 1px solid #b7eb8f;
}

.status-tag.warning {
  background-color: #fffbe6;
  color: #faad14;
  border: 1px solid #ffd591;
}

.status-tag.error {
  background-color: #fff2f0;
  color: #ff4d4f;
  border: 1px solid #ffbb96;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .dashboard-container {
    padding: 10px;
  }

  .stats-cards {
    grid-template-columns: 1fr;
  }

  .activity-item {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .panel-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }
}
</style>