<template>
  <div class="users-container">
    <!-- 顶部筛选栏 -->
    <div class="filter-bar">
      <div class="filter-group">
        <input
          type="text"
          v-model="searchKeyword"
          placeholder="搜索用户名..."
          class="search-input"
        />
        <select v-model="selectedRole" class="role-select">
          <option value="">全部</option>
          <option value="Admin">Admin</option>
          <option value="Editor">Editor</option>
          <option value="Viewer">Viewer</option>
        </select>
      </div>
      <button @click="openModal" class="add-btn">新增用户</button>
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
              <img :src="user.avatar" alt="头像" class="avatar" />
              <span>{{ user.name }}</span>
            </td>
            <td>{{ maskPhone(user.phone) }}</td>
            <td>
              <span :class="`role-tag ${user.role.toLowerCase()}`">{{ user.role }}</span>
            </td>
            <td>
              <span :class="`status ${user.status}`">
                <span class="status-dot"></span>
                {{ user.status === 'active' ? 'Active' : 'Inactive' }}
              </span>
            </td>
            <td class="action-buttons">
              <button @click="editUser(user)" class="edit-btn">编辑</button>
              <button @click="deleteUser(user.id)" class="delete-btn">删除</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- 新增/编辑弹窗 -->
    <div v-if="showModal" class="modal-overlay" @click.self="closeModal">
      <div class="modal">
        <div class="modal-header">
          <h2>{{ editingUser ? '编辑用户' : '新增用户' }}</h2>
          <button @click="closeModal" class="close-btn">&times;</button>
        </div>
        <div class="modal-body">
          <form @submit.prevent="saveUser">
            <div class="form-group">
              <label for="name">姓名</label>
              <input
                type="text"
                id="name"
                v-model="formData.name"
                required
                class="form-input"
              />
            </div>
            <div class="form-group">
              <label for="phone">手机号</label>
              <input
                type="text"
                id="phone"
                v-model="formData.phone"
                required
                class="form-input"
              />
              <span v-if="phoneError" class="error-message">{{ phoneError }}</span>
            </div>
            <div class="form-group">
              <label for="role">角色</label>
              <select id="role" v-model="formData.role" required class="form-input">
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
                  v-model="formData.status"
                  class="switch"
                />
                <label for="status" class="switch-label"></label>
                <span>Active</span>
              </div>
            </div>
            <div class="form-actions">
              <button type="button" @click="closeModal" class="cancel-btn">取消</button>
              <button type="submit" class="save-btn">保存</button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Users',
  data() {
    return {
      users: [
        {
          id: 1,
          name: '张三',
          phone: '13812345678',
          role: 'Admin',
          status: 'active',
          avatar: 'https://via.placeholder.com/40',
        },
        {
          id: 2,
          name: '李四',
          phone: '13987654321',
          role: 'Editor',
          status: 'active',
          avatar: 'https://via.placeholder.com/40',
        },
        {
          id: 3,
          name: '王五',
          phone: '13711223344',
          role: 'Viewer',
          status: 'inactive',
          avatar: 'https://via.placeholder.com/40',
        },
        {
          id: 4,
          name: '赵六',
          phone: '13655667788',
          role: 'Editor',
          status: 'active',
          avatar: 'https://via.placeholder.com/40',
        },
        {
          id: 5,
          name: '孙七',
          phone: '13599887766',
          role: 'Admin',
          status: 'inactive',
          avatar: 'https://via.placeholder.com/40',
        },
      ],
      searchKeyword: '',
      selectedRole: '',
      showModal: false,
      editingUser: null,
      formData: {
        name: '',
        phone: '',
        role: 'Viewer',
        status: 'active',
      },
      phoneError: '',
    };
  },
  computed: {
    filteredUsers() {
      return this.users.filter((user) => {
        const matchesSearch = user.name.toLowerCase().includes(this.searchKeyword.toLowerCase());
        const matchesRole = this.selectedRole ? user.role === this.selectedRole : true;
        return matchesSearch && matchesRole;
      });
    },
  },
  methods: {
    maskPhone(phone) {
      if (!phone || phone.length !== 11) return phone;
      return phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2');
    },
    validatePhone(phone) {
      const phoneRegex = /^1[3-9]\d{9}$/;
      return phoneRegex.test(phone);
    },
    openModal() {
      this.editingUser = null;
      this.formData = {
        name: '',
        phone: '',
        role: 'Viewer',
        status: 'active',
      };
      this.phoneError = '';
      this.showModal = true;
    },
    editUser(user) {
      this.editingUser = user;
      this.formData = {
        name: user.name,
        phone: user.phone,
        role: user.role,
        status: user.status,
      };
      this.phoneError = '';
      this.showModal = true;
    },
    closeModal() {
      this.showModal = false;
      this.editingUser = null;
      this.phoneError = '';
    },
    saveUser() {
      // 手机号校验
      if (!this.validatePhone(this.formData.phone)) {
        this.phoneError = '请输入有效的中国大陆11位手机号';
        return;
      }

      if (this.editingUser) {
        // 编辑模式
        const index = this.users.findIndex((user) => user.id === this.editingUser.id);
        if (index !== -1) {
          this.users[index] = {
            ...this.users[index],
            ...this.formData,
          };
        }
      } else {
        // 新增模式
        const newId = Math.max(...this.users.map((user) => user.id)) + 1;
        this.users.push({
          id: newId,
          ...this.formData,
          avatar: 'https://via.placeholder.com/40',
        });
      }

      this.closeModal();
    },
    deleteUser(id) {
      if (window.confirm('确定要删除该用户吗？')) {
        const index = this.users.findIndex((user) => user.id === id);
        if (index !== -1) {
          this.users.splice(index, 1);
        }
      }
    },
  },
};
</script>

<style scoped>
.users-container {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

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
  background-color: #f5f7fa;
  font-weight: 600;
  color: #333;
}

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

.role-tag {
  display: inline-block;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

.role-tag.admin {
  background-color: #2196F3;
  color: white;
}

.role-tag.editor {
  background-color: #9E9E9E;
  color: white;
}

.role-tag.viewer {
  background-color: #FFC107;
  color: #333;
}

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
  background-color: #F44336;
}

.action-buttons {
  display: flex;
  gap: 8px;
}

.edit-btn {
  padding: 4px 8px;
  background-color: #2196F3;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 12px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.edit-btn:hover {
  background-color: #1976D2;
}

.delete-btn {
  padding: 4px 8px;
  background-color: #F44336;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 12px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.delete-btn:hover {
  background-color: #D32F2F;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 1000;
  display: block;
}

.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
  width: 90%;
  max-width: 500px;
  overflow: hidden;
  z-index: 1001;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  background-color: #f5f7fa;
  border-bottom: 1px solid #eee;
}

.modal-header h2 {
  margin: 0;
  font-size: 18px;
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
  background-color: #eee;
  color: #333;
}

.modal-body {
  padding: 20px;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
  color: #333;
}

.form-input {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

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
  height: 16px;
  width: 16px;
  left: 4px;
  bottom: 4px;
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

.error-message {
  display: block;
  margin-top: 5px;
  color: #F44336;
  font-size: 12px;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 20px;
}

.cancel-btn {
  padding: 8px 16px;
  background-color: #f5f7fa;
  color: #333;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.cancel-btn:hover {
  background-color: #eee;
}

.save-btn {
  padding: 8px 16px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.save-btn:hover {
  background-color: #45a049;
}
</style>
