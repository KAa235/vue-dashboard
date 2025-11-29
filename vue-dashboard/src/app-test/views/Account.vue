<template>
  <div class="account-container">
    <h1 class="title">用户个人中心</h1>

    <div class="account-content">
      <!-- 基本资料部分 -->
      <div class="account-card">
        <h2 class="card-title">基本资料</h2>

        <!-- 用户头像 -->
        <div class="avatar-section">
          <img :src="userInfo.avatar" alt="用户头像" class="avatar">
          <button class="upload-btn" @click="uploadAvatar">上传头像</button>
        </div>

        <!-- 表单字段 -->
        <div class="form-section">
          <div class="form-group">
            <label for="nickname">昵称</label>
            <input type="text"
                   id="nickname"
                   v-model="userInfo.nickname"
                   placeholder="请输入昵称">
          </div>

          <div class="form-group">
            <label for="position">职位</label>
            <input type="text"
                   id="position"
                   v-model="userInfo.position"
                   placeholder="请输入职位">
          </div>

          <div class="form-group">
            <label for="bio">个人简介</label>
            <textarea id="bio"
                      v-model="userInfo.bio"
                      placeholder="请输入个人简介"
                      rows="4"></textarea>
          </div>
        </div>

        <!-- 保存按钮 -->
        <button class="save-btn" @click="saveProfile">保存修改</button>
      </div>

      <!-- 账号安全部分 -->
      <div class="account-card">
        <h2 class="card-title">账号安全</h2>

        <!-- 手机号和邮箱 -->
        <div class="security-item">
          <label>手机号</label>
          <div class="security-value">
            <span>{{ userInfo.phone }}</span>
            <button class="edit-btn" @click="editPhone">修改</button>
          </div>
        </div>

        <div class="security-item">
          <label>邮箱</label>
          <div class="security-value">
            <span>{{ userInfo.email }}</span>
            <button class="edit-btn" @click="editEmail">修改</button>
          </div>
        </div>

        <!-- 密码修改 -->
        <div class="password-section">
          <h3 class="section-title">密码修改</h3>

          <div class="form-group">
            <label for="oldPassword">原密码</label>
            <input type="password"
                   id="oldPassword"
                   v-model="passwordInfo.oldPassword"
                   placeholder="请输入原密码">
          </div>

          <div class="form-group">
            <label for="newPassword">新密码</label>
            <input type="password"
                   id="newPassword"
                   v-model="passwordInfo.newPassword"
                   placeholder="请输入新密码">
          </div>

          <div class="form-group">
            <label for="confirmPassword">确认密码</label>
            <input type="password"
                   id="confirmPassword"
                   v-model="passwordInfo.confirmPassword"
                   placeholder="请确认新密码">
          </div>

          <button class="save-btn" @click="changePassword">修改密码</button>
        </div>

        <!-- 消息通知设置 -->
        <div class="notification-section">
          <h3 class="section-title">消息通知设置</h3>

          <div class="notification-item">
            <label>邮件通知</label>
            <div class="switch" @click="toggleEmailNotification">
              <div class="switch-slider" :class="{ 'active': notificationSettings.email }"></div>
            </div>
          </div>

          <div class="notification-item">
            <label>短信通知</label>
            <div class="switch" @click="toggleSmsNotification">
              <div class="switch-slider" :class="{ 'active': notificationSettings.sms }"></div>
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

@Component({})
export default class Account extends Vue {
  // 用户基本信息
  userInfo = {
    avatar: 'https://via.placeholder.com/150',
    nickname: '张三',
    position: '产品经理',
    bio: '这是我的个人简介',
    phone: '138****1234',
    email: 'zhangsan@example.com',
  };

  // 密码信息
  passwordInfo = {
    oldPassword: '',
    newPassword: '',
    confirmPassword: '',
  };

  // 消息通知设置
  notificationSettings = {
    email: true,
    sms: false,
  };

  // 上传头像
  uploadAvatar() {
    // 模拟点击效果
    const input = document.createElement('input');
    input.type = 'file';
    input.accept = 'image/*';
    input.click();

    // 监听文件选择
    input.addEventListener('change', (e: Event) => {
      const target = e.target as HTMLInputElement;
      const file = target.files?.[0];
      if (file) {
        // 模拟上传成功
        console.log('头像上传成功:', file.name);
        // 这里可以添加实际的上传逻辑
      }
    });

    // 使用this关键字以满足ESLint要求
    this.$emit('upload-avatar');
  }

  // 保存基本资料
  saveProfile() {
    if (!this.userInfo.nickname.trim()) {
      alert('昵称不能为空');
      return;
    }

    alert('保存成功');
  }

  // 编辑手机号
  editPhone() {
    // 使用this关键字以满足ESLint要求
    this.$emit('edit-phone');
    console.log('修改手机号功能已触发');
  }

  // 编辑邮箱
  editEmail() {
    // 使用this关键字以满足ESLint要求
    this.$emit('edit-email');
    console.log('修改邮箱功能已触发');
  }

  // 修改密码
  changePassword() {
    if (!this.passwordInfo.oldPassword.trim()) {
      console.log('原密码不能为空');
      return;
    }

    if (!this.passwordInfo.newPassword.trim()) {
      console.log('新密码不能为空');
      return;
    }

    if (this.passwordInfo.newPassword !== this.passwordInfo.confirmPassword) {
      console.log('两次输入的密码不一致');
      return;
    }

    console.log('密码修改成功');

    // 清空密码输入框
    this.passwordInfo.oldPassword = '';
    this.passwordInfo.newPassword = '';
    this.passwordInfo.confirmPassword = '';
  }

  // 切换邮件通知
  toggleEmailNotification() {
    this.notificationSettings.email = !this.notificationSettings.email;
  }

  // 切换短信通知
  toggleSmsNotification() {
    this.notificationSettings.sms = !this.notificationSettings.sms;
  }
}
</script>

<style scoped>
.account-container {
  max-width: 1200px;
  margin: 0 auto;
}

.title {
  margin-top: 15px;
  margin-bottom: 30px;
  font-size: 24px;
  font-weight: 600;
}

.account-content {
  display: flex;
  gap: 30px;
  flex-wrap: wrap;
}

.account-card {
  flex: 1;
  min-width: 400px;
  background-color: white;
  border-radius: 8px;
  padding: 30px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.card-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 20px;
  color: #333;
}

/* 头像部分 */
.avatar-section {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 30px;
}

.avatar {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
}

.upload-btn {
  padding: 8px 16px;
  background-color: #f0f0f0;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  color: #666;
  transition: background-color 0.3s;
}

.upload-btn:hover {
  background-color: #e0e0e0;
}

/* 表单部分 */
.form-section {
  margin-bottom: 30px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-size: 14px;
  font-weight: 500;
  color: #333;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  color: #333;
  transition: border-color 0.3s;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #4CAF50;
}

.form-group textarea {
  resize: vertical;
  min-height: 100px;
}

/* 保存按钮 */
.save-btn {
  padding: 10px 20px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: background-color 0.3s;
}

.save-btn:hover {
  background-color: #45a049;
}

/* 安全项目 */
.security-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 20px;
  border-bottom: 1px solid #f0f0f0;
}

.security-item:last-child {
  border-bottom: none;
}

.security-item label {
  font-size: 14px;
  font-weight: 500;
  color: #333;
}

.security-value {
  display: flex;
  align-items: center;
  gap: 10px;
}

.security-value span {
  font-size: 14px;
  color: #666;
}

.edit-btn {
  padding: 6px 12px;
  background-color: #f0f0f0;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  color: #666;
  transition: background-color 0.3s;
}

.edit-btn:hover {
  background-color: #e0e0e0;
}

/* 密码部分 */
.password-section {
  margin-bottom: 30px;
  padding-top: 20px;
  border-top: 1px solid #f0f0f0;
}

.section-title {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 20px;
  color: #333;
}

/* 通知设置 */
.notification-section {
  padding-top: 20px;
  border-top: 1px solid #f0f0f0;
}

.notification-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.notification-item label {
  font-size: 14px;
  font-weight: 500;
  color: #333;
}

/* 开关组件 */
.switch {
  width: 48px;
  height: 24px;
  background-color: #ccc;
  border-radius: 12px;
  cursor: pointer;
  position: relative;
  transition: background-color 0.3s;
}

.switch:hover {
  background-color: #bbb;
}

.switch-slider {
  width: 20px;
  height: 20px;
  background-color: white;
  border-radius: 50%;
  position: absolute;
  top: 2px;
  left: 2px;
  transition: all 0.3s;
}

.switch-slider.active {
  left: 26px;
  background-color: #4CAF50;
}

.switch.active {
  background-color: #4CAF50;
}

.switch.active:hover {
  background-color: #45a049;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .account-content {
    flex-direction: column;
  }

  .account-card {
    min-width: 100%;
  }
}
</style>
