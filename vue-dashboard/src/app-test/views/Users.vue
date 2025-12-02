<template>
  <div class="user-management-container">
    <!-- 顶部筛选栏 -->
    <div class="filter-bar">
      <div class="filter-group">
        <input
          v-model="searchKeyword"
          type="text"
          placeholder="搜索用户名..."
          class="search-input"
        />
        <select v-model="selectedRole" class="role-select">
          <option value="all">全部</option>
          <option value="Admin">Admin</option>
          <option value="Editor">Editor</option>
          <option value="Viewer">Viewer</option>
        </select>
      </div>
      <button class="add-btn" @click="openModal('add')">新增用户</button>
    </div>

    <!-- 用户表格 -->
    <div class="table-container">
      <table class="user-table">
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
              <div class="avatar">{{ user.name.charAt(0) }}</div>
              <span>{{ user.name }}</span>
            </td>
            <td>{{ maskPhone(user.phone) }}</td>
            <td>
              <span :class="['role-tag', user.role]">{{ user.role }}</span>
            </td>
            <td>
              <div class="status">
                <span :class="['status-dot', user.status]"></span>
                <span>{{ user.status }}</span>
              </div>
            </td>
            <td class="actions">
              <button class="edit-btn" @click="openModal('edit', user)">编辑</button>
              <button class="delete-btn" @click="deleteUser(user.id)">删除</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- 新增/编辑弹窗 -->
    <div class="modal-overlay" v-if="modalVisible" @click.self="closeModal">
      <div class="modal">
        <div class="modal-header">
          <h3>{{ modalType === 'add' ? '新增用户' : '编辑用户' }}</h3>
          <button class="close-btn" @click="closeModal">×</button>
        </div>
        <div class="modal-body">
          <form @submit.prevent="saveUser">
            <div class="form-group">
              <label>姓名</label>
              <input v-model="formData.name" type="text" required class="form-input" />
            </div>
            <div class="form-group">
              <label>手机号</label>
              <input v-model="formData.phone" type="tel" class="form-input" />
              <span v-if="phoneError" class="error-message">请输入有效的中国大陆11位手机号</span>
            </div>
            <div class="form-group">
              <label>角色</label>
              <select v-model="formData.role" class="form-input">
                <option value="Admin">Admin</option>
                <option value="Editor">Editor</option>
                <option value="Viewer">Viewer</option>
              </select>
            </div>
            <div class="form-group">
              <label>状态</label>
              <div class="switch-container">
                <span>Active</span>
                <label class="switch">
                  <input
                    v-model="formData.status"
                    type="checkbox"
                    true-value="Active"
                    false-value="Inactive"
                  />
                  <span class="slider round"></span>
                </label>
                <span>Inactive</span>
              </div>
            </div>
            <div class="form-actions">
              <button type="button" class="cancel-btn" @click="closeModal">取消</button>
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
      searchKeyword: '',
      selectedRole: 'all',
      modalVisible: false,
      modalType: 'add',
      phoneError: false,
      formData: {
        id: '',
        name: '',
        phone: '',
        role: 'Admin',
        status: 'Active',
      },
      users: [
        {
          id: 1, name: '张三', phone: '13800138000', role: 'Admin', status: 'Active',
        },
        {
          id: 2, name: '李四', phone: '13900139000', role: 'Editor', status: 'Active',
        },
        {
          id: 3, name: '王五', phone: '13700137000', role: 'Viewer', status: 'Inactive',
        },
        {
          id: 4, name: '赵六', phone: '13600136000', role: 'Editor', status: 'Active',
        },
        {
          id: 5, name: '孙七', phone: '13500135000', role: 'Viewer', status: 'Active',
        },
      ],
    };
  },
  computed: {
    filteredUsers() {
      return this.users.filter((user) => {
        const matchesSearch = user.name.includes(this.searchKeyword);
        const matchesRole = this.selectedRole === 'all' || user.role === this.selectedRole;
        return matchesSearch && matchesRole;
      });
    },
  },
  methods: {
    maskPhone(phone) {
      return phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2');
    },
    openModal(type, user = null) {
      this.modalType = type;
      this.phoneError = false;
      if (type === 'add') {
        this.formData = {
          id: Date.now(),
          name: '',
          phone: '',
          role: 'Admin',
          status: 'Active',
        };
      } else {
        this.formData = { ...user };
      }
      this.modalVisible = true;
    },
    closeModal() {
      this.modalVisible = false;
    },
    validatePhone(phone) {
      const reg = /^1[3-9]\d{9}$/;
      return reg.test(phone);
    },
    saveUser() {
      this.phoneError = !this.validatePhone(this.formData.phone);
      if (this.phoneError) return;

      if (this.modalType === 'add') {
        this.users.push({ ...this.formData });
      } else {
        const index = this.users.findIndex((u) => u.id === this.formData.id);
        if (index !== -1) {
          this.users[index] = { ...this.formData };
        }
      }
      this.closeModal();
    },
    deleteUser(id) {
      // eslint-disable-next-line no-alert
      if (window.confirm('确定要删除该用户吗？')) {
        this.users = this.users.filter((user) => user.id !== id);
      }
    },
  },
};
</script>

<style scoped>
.user-management-container {
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI',
    Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 8px;
}

.filter-group {
  display: flex;
  gap: 10px;
}

.search-input {
  padding: 8px 12px;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  font-size: 14px;
  width: 200px;
}

.role-select {
  padding: 8px 12px;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  font-size: 14px;
}

.add-btn {
  background: #28a745;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.add-btn:hover {
  background: #218838;
}

.table-container {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.user-table {
  width: 100%;
  border-collapse: collapse;
}

.user-table th {
  background: #f8f9fa;
  padding: 12px;
  text-align: left;
  border-bottom: 2px solid #dee2e6;
  font-weight: 600;
}

.user-table td {
  padding: 12px;
  border-bottom: 1px solid #dee2e6;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
}

.avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: #007bff;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 500;
}

.role-tag {
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  color: white;
  font-weight: 500;
}

.role-tag.Admin {
  background: #007bff;
}

.role-tag.Editor {
  background: #6c757d;
}

.role-tag.Viewer {
  background: #17a2b8;
}

.status {
  display: flex;
  align-items: center;
  gap: 6px;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.status-dot.Active {
  background: #28a745;
}

.status-dot.Inactive {
  background: #dc3545;
}

.actions {
  display: flex;
  gap: 10px;
}

.edit-btn {
  color: #007bff;
  border: none;
  background: none;
  cursor: pointer;
  font-size: 14px;
}

.edit-btn:hover {
  text-decoration: underline;
}

.delete-btn {
  color: #dc3545;
  border: none;
  background: none;
  cursor: pointer;
  font-size: 14px;
}

.delete-btn:hover {
  text-decoration: underline;
}



.form-group {
  margin-bottom: 16px;
}

.form-group label {
  display: block;
  margin-bottom: 4px;
  font-weight: 500;
  font-size: 14px;
}

.form-input {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.error-message {
  color: #dc3545;
  font-size: 12px;
  margin-top: 4px;
  display: block;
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

.slider {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: #ccc;
  transition: .4s;
  border-radius: 24px;
}

.slider:before {
  position: absolute;
  content: "";
  height: 16px;
  width: 16px;
  left: 4px;
  bottom: 4px;
  background-color: white;
  transition: .4s;
  border-radius: 50%;
}

input:checked + .slider {
  background-color: #28a745;
}

input:checked + .slider:before {
  transform: translateX(24px);
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 20px;
}

.cancel-btn {
  padding: 8px 16px;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  background: white;
  cursor: pointer;
  font-size: 14px;
}

.save-btn {
  background: #007bff;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.save-btn:hover {
  background: #0069d9;
}
</style>

<style>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
  pointer-events: auto;
  transform: translateZ(0);
}

.modal {
  background: white;
  border-radius: 8px;
  width: 400px;
  max-width: 90%;
  position: relative;
  z-index: 10000;
  pointer-events: auto;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
  transform: translateZ(0);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  border-bottom: 1px solid #dee2e6;
}

.modal-header h3 {
  margin: 0;
  font-size: 18px;
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #6c757d;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-body {
  padding: 16px;
}
</style>
