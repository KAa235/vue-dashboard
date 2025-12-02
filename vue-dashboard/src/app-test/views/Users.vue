<template>
  <div class="users-container">
    <!-- 顶部筛选栏 -->
    <div class="filter-bar">
      <div class="filter-group">
        <input
          type="text"
          placeholder="搜索用户名..."
          v-model="searchKeyword"
          class="search-input"
        />
        <select v-model="selectedRole" class="role-select">
          <option value="">全部</option>
          <option value="Admin">Admin</option>
          <option value="Editor">Editor</option>
          <option value="Viewer">Viewer</option>
        </select>
      </div>
      <button @click="openModal('add')" class="add-btn">新增用户</button>
    </div>

    <!-- 用户数据表格 -->
    <div class="table-container">
      <table class="users-table">
        <thead>
          <tr>
            <th>ID</th>
            <th>用户</th>
            <th>手机号</th>
            <th>角色</th>
            <th>状态</th>
            <th>操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="user in filteredUsers" :key="user.id">
            <td>{{ user.id }}</td>
            <td class="user-info">
              <img :src="user.avatar" alt="avatar" class="avatar" />
              <span>{{ user.name }}</span>
            </td>
            <td>{{ maskPhone(user.phone) }}</td>
            <td>
              <span :class="['role-tag', user.role.toLowerCase()]">{{ user.role }}</span>
            </td>
            <td>
              <span :class="['status', user.status ? 'active' : 'inactive']">
                <span class="status-dot"></span>
                {{ user.status ? 'Active' : 'Inactive' }}
              </span>
            </td>
            <td class="actions">
              <button @click="openModal('edit', user)" class="edit-btn">编辑</button>
              <button @click="deleteUser(user.id)" class="delete-btn">删除</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- 新增/编辑弹窗 -->
    <div v-if="modalVisible" class="modal-overlay" @click="closeModal">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h2>{{ currentUser.id ? '编辑用户' : '新增用户' }}</h2>
          <button @click="closeModal" class="close-btn">×</button>
        </div>
        <div class="modal-body">
          <form @submit.prevent="saveUser">
            <div class="form-group">
              <label for="name">姓名</label>
              <input
                type="text"
                id="name"
                v-model="currentUser.name"
                required
                class="form-input"
              />
            </div>
            <div class="form-group">
              <label for="phone">手机号</label>
              <input
                type="text"
                id="phone"
                v-model="currentUser.phone"
                required
                class="form-input"
              />
              <span v-if="phoneError" class="error-message">{{ phoneError }}</span>
            </div>
            <div class="form-group">
              <label for="role">角色</label>
              <select id="role" v-model="currentUser.role" required class="form-select">
                <option value="Admin">Admin</option>
                <option value="Editor">Editor</option>
                <option value="Viewer">Viewer</option>
              </select>
            </div>
            <div class="form-group">
              <label for="status">状态</label>
              <div class="switch-container">
                <span>Inactive</span>
                <input
                  type="checkbox"
                  id="status"
                  v-model="currentUser.status"
                  class="switch"
                />
                <label for="status" class="switch-label"></label>
                <span>Active</span>
              </div>
            </div>
            <div class="modal-footer">
              <button type="button" @click="closeModal" class="cancel-btn">取消</button>
              <button type="submit" class="save-btn">保存</button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { Component, Vue } from 'vue-property-decorator';

@Component
export default class Users extends Vue {
  // 搜索关键词
  searchKeyword: string = '';

  // 选中的角色
  selectedRole: string = '';

  // 模态框可见性
  modalVisible: boolean = false;

  // 当前编辑的用户
  currentUser: any = {
    id: null,
    name: '',
    phone: '',
    role: 'Viewer',
    status: true,
    avatar: 'https://via.placeholder.com/40',
  };

  // 手机号错误信息
  phoneError: string = '';

  // 用户数据
  users: any[] = [
    {
      id: 1,
      name: '张三',
      phone: '13800138000',
      role: 'Admin',
      status: true,
      avatar: 'https://via.placeholder.com/40',
    },
    {
      id: 2,
      name: '李四',
      phone: '13800138001',
      role: 'Editor',
      status: true,
      avatar: 'https://via.placeholder.com/40',
    },
    {
      id: 3,
      name: '王五',
      phone: '13800138002',
      role: 'Viewer',
      status: false,
      avatar: 'https://via.placeholder.com/40',
    },
    {
      id: 4,
      name: '赵六',
      phone: '13800138003',
      role: 'Editor',
      status: true,
      avatar: 'https://via.placeholder.com/40',
    },
    {
      id: 5,
      name: '孙七',
      phone: '13800138004',
      role: 'Viewer',
      status: true,
      avatar: 'https://via.placeholder.com/40',
    },
  ];

  // 过滤后的用户数据
  get filteredUsers() {
    return this.users.filter((user) => {
      // 用户名匹配
      const nameMatch = user.name.toLowerCase().includes(this.searchKeyword.toLowerCase());
      // 角色匹配
      const roleMatch = !this.selectedRole || user.role === this.selectedRole;
      // 同时满足两个条件
      return nameMatch && roleMatch;
    });
  }

  // 手机号脱敏
  // eslint-disable-next-line class-methods-use-this
  maskPhone(phone: string) {
    if (!phone) return '';
    return phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2');
  }

  // 验证手机号
  validatePhone(phone: string) {
    const reg = /^1[3-9]\d{9}$/;
    if (!reg.test(phone)) {
      this.phoneError = '请输入有效的11位手机号';
      return false;
    }
    this.phoneError = '';
    return true;
  }

  // 打开模态框
  openModal(type: string, user?: any) {
    this.modalVisible = true;
    if (type === 'add') {
      // 新增模式
      this.currentUser = {
        id: null,
        name: '',
        phone: '',
        role: 'Viewer',
        status: true,
        avatar: 'https://via.placeholder.com/40',
      };
    } else if (type === 'edit' && user) {
      // 编辑模式
      this.currentUser = { ...user };
    }
    this.phoneError = '';
  }

  // 关闭模态框
  closeModal() {
    this.modalVisible = false;
    this.phoneError = '';
  }

  // 保存用户
  saveUser() {
    // 验证手机号
    if (!this.validatePhone(this.currentUser.phone)) {
      return;
    }

    if (this.currentUser.id) {
      // 编辑模式
      const index = this.users.findIndex((user) => user.id === this.currentUser.id);
      if (index !== -1) {
        this.users[index] = { ...this.currentUser };
      }
    } else {
      // 新增模式
      const newId = Math.max(...this.users.map((user) => user.id), 0) + 1;
      this.users.push({
        ...this.currentUser,
        id: newId,
      });
    }

    // 关闭模态框
    this.closeModal();
  }

  // 删除用户
  deleteUser(id: number) {
    // eslint-disable-next-line no-alert
    if (window.confirm('确定要删除该用户吗？')) {
      const index = this.users.findIndex((user) => user.id === id);
      if (index !== -1) {
        this.users.splice(index, 1);
      }
    }
  }
}
</script>

<style scoped>
.users-container {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

/* 筛选栏样式 */
.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding: 15px;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.filter-group {
  display: flex;
  gap: 10px;
}

.search-input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  width: 200px;
}

.role-select {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  background-color: white;
}

.add-btn {
  padding: 8px 16px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.add-btn:hover {
  background-color: #45a049;
}

/* 表格样式 */
.table-container {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.users-table {
  width: 100%;
  border-collapse: collapse;
}

.users-table th,
.users-table td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #eee;
}

.users-table th {
  background-color: #f8f9fa;
  font-weight: 600;
  color: #495057;
}

.users-table tbody tr:hover {
  background-color: #f8f9fa;
}

/* 用户信息样式 */
.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}

/* 角色标签样式 */
.role-tag {
  display: inline-block;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

.role-tag.admin {
  background-color: #e3f2fd;
  color: #1976d2;
}

.role-tag.editor {
  background-color: #f5f5f5;
  color: #616161;
}

.role-tag.viewer {
  background-color: #e8f5e9;
  color: #388e3c;
}

/* 状态样式 */
.status {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.status.active .status-dot {
  background-color: #4CAF50;
}

.status.inactive .status-dot {
  background-color: #f44336;
}

.status.active {
  color: #4CAF50;
}

.status.inactive {
  color: #f44336;
}

/* 操作按钮样式 */
.actions {
  display: flex;
  gap: 8px;
}

.edit-btn,
.delete-btn {
  padding: 4px 8px;
  border: none;
  border-radius: 4px;
  font-size: 12px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.edit-btn {
  background-color: #2196F3;
  color: white;
}

.edit-btn:hover {
  background-color: #1976D2;
}

.delete-btn {
  background-color: #f44336;
  color: white;
}

.delete-btn:hover {
  background-color: #d32f2f;
}

/* 模态框样式 */
body .modal-overlay {
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  width: 100% !important;
  height: 100% !important;
  background-color: rgba(0, 0, 0, 0.5) !important;
  display: flex !important;
  justify-content: center !important;
  align-items: center !important;
  z-index: 1000 !important;
}

body .modal-content {
  background-color: white !important;
  border-radius: 8px !important;
  width: 90% !important;
  max-width: 500px !important;
  max-height: 90vh !important;
  overflow-y: auto !important;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3) !important;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  border-bottom: 1px solid #eee;
}

.modal-header h2 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  color: #999;
  cursor: pointer;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 50%;
  transition: background-color 0.3s, color 0.3s;
}

.close-btn:hover {
  background-color: #f5f5f5;
  color: #333;
}

.modal-body {
  padding: 20px;
}

/* 表单样式 */
.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
  color: #333;
  font-size: 14px;
}

.form-input,
.form-select {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
  transition: border-color 0.3s;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: #2196F3;
}

.error-message {
  display: block;
  margin-top: 5px;
  color: #f44336;
  font-size: 12px;
}

/* 开关样式 */
.switch-container {
  display: flex;
  align-items: center;
  gap: 10px;
}

.switch {
  position: relative;
  display: inline-block;
  width: 48px;
  height: 24px;
}

.switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.switch-label {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: #ccc;
  transition: 0.4s;
  border-radius: 24px;
}

.switch-label:before {
  position: absolute;
  content: "";
  height: 18px;
  width: 18px;
  left: 3px;
  bottom: 3px;
  background-color: white;
  transition: 0.4s;
  border-radius: 50%;
}

input:checked + .switch-label {
  background-color: #4CAF50;
}

input:checked + .switch-label:before {
  transform: translateX(24px);
}

/* 模态框底部样式 */
.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 20px;
  padding-top: 15px;
  border-top: 1px solid #eee;
}

.cancel-btn,
.save-btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.cancel-btn {
  background-color: #f5f5f5;
  color: #666;
}

.cancel-btn:hover {
  background-color: #e0e0e0;
}

.save-btn {
  background-color: #2196F3;
  color: white;
}

.save-btn:hover {
  background-color: #1976D2;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .users-container {
    padding: 10px;
  }

  .filter-bar {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
  }

  .filter-group {
    flex-direction: column;
  }

  .search-input,
  .role-select {
    width: 100%;
  }

  .table-container {
    overflow-x: auto;
  }

  .users-table {
    min-width: 600px;
  }
}
</style>
