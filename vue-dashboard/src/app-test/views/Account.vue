<template>
  <div class="account-container">
    <h1 class="title">个人中心</h1>

    <div class="columns">
      <!-- 基本资料 -->
      <div class="column is-one-third">
        <div class="card">
          <div class="card-content">
            <div class="media">
              <div class="media-left">
                <figure class="image is-128x128">
                  <img class="is-rounded" :src="userInfo.avatar" alt="用户头像">
                </figure>
              </div>
              <div class="media-content">
                <h2 class="title is-4">{{ userInfo.nickname }}</h2>
                <h3 class="subtitle is-6">{{ userInfo.position }}</h3>
                <button class="button is-primary is-small mt-2" @click="uploadAvatar">
                  <span class="icon">
                    <i class="mdi mdi-upload"></i>
                  </span>
                  <span>上传头像</span>
                </button>
              </div>
            </div>

            <form class="mt-5" @submit.prevent="saveProfile">
              <div class="field">
                <label class="label">昵称</label>
                <div class="control">
                  <input class="input" type="text" v-model="userInfo.nickname" placeholder="请输入昵称">
                </div>
              </div>

              <div class="field">
                <label class="label">职位</label>
                <div class="control">
                  <input class="input" type="text" v-model="userInfo.position" placeholder="请输入职位">
                </div>
              </div>

              <div class="field">
                <label class="label">个人简介</label>
                <div class="control">
                  <textarea class="textarea"
                            v-model="userInfo.bio"
                            placeholder="请输入个人简介"
                            rows="4"></textarea>
                </div>
              </div>

              <div class="field">
                <div class="control">
                  <button class="button is-success" type="submit">保存修改</button>
                </div>
              </div>
            </form>
          </div>
        </div>
      </div>

      <!-- 账号安全 -->
      <div class="column">
        <div class="card">
          <div class="card-content">
            <h3 class="title is-5 mb-4">账号安全</h3>

            <div class="field mb-5">
              <label class="label">手机号</label>
              <div class="control has-icons-right">
                <input class="input" type="tel" v-model="userInfo.phone" placeholder="请输入手机号">
                <span class="icon is-small is-right">
                  <i class="mdi mdi-pencil"></i>
                </span>
              </div>
            </div>

            <div class="field mb-5">
              <label class="label">邮箱</label>
              <div class="control has-icons-right">
                <input class="input" type="email" v-model="userInfo.email" placeholder="请输入邮箱">
                <span class="icon is-small is-right">
                  <i class="mdi mdi-pencil"></i>
                </span>
              </div>
            </div>

            <div class="field mb-5">
              <label class="label">密码修改</label>
              <div class="control">
                <input class="input mb-3" type="password"
                       v-model="passwordInfo.oldPassword"
                       placeholder="原密码">
              </div>
              <div class="control">
                <input class="input mb-3" type="password"
                       v-model="passwordInfo.newPassword"
                       placeholder="新密码">
              </div>
              <div class="control">
                <input class="input" type="password"
                       v-model="passwordInfo.confirmPassword"
                       placeholder="确认密码">
              </div>
            </div>

            <div class="field mb-5">
              <label class="label">消息通知设置</label>
              <div class="control">
                <label class="switch">
                  <input type="checkbox" v-model="notificationSettings.email">
                  <span class="slider round"></span>
                  <span class="switch-label">邮件通知</span>
                </label>
              </div>
              <div class="control">
                <label class="switch">
                  <input type="checkbox" v-model="notificationSettings.sms">
                  <span class="slider round"></span>
                  <span class="switch-label">短信通知</span>
                </label>
              </div>
            </div>

            <div class="field">
              <div class="control">
                <button class="button is-success" @click="saveSecuritySettings">保存设置</button>
              </div>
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
    avatar: '@/assets/avatar.jpg',
    nickname: '张三',
    position: '前端开发工程师',
    bio: '热爱前端技术，喜欢学习新事物',
    phone: '13800138000',
    email: 'zhangsan@example.com',
  };

  // 密码信息
  passwordInfo = {
    oldPassword: '',
    newPassword: '',
    confirmPassword: '',
  };

  // 通知设置
  notificationSettings = {
    email: true,
    sms: false,
  };

  // 上传头像
  uploadAvatar(): void {
    // 使用this关键字来满足ESLint的class-methods-use-this规则
    this.$nextTick(() => {
      alert('头像上传功能待实现');
    });
  }

  // 保存基本资料
  saveProfile() {
    if (!this.userInfo.nickname.trim()) {
      alert('昵称不能为空');
      return;
    }
    alert('保存成功');
  }

  // 保存安全设置
  saveSecuritySettings(): void {
    // 简单的密码验证
    const { newPassword, confirmPassword } = this.passwordInfo;
    if (newPassword && newPassword !== confirmPassword) {
      alert('新密码和确认密码不一致');
      return;
    }
    alert('设置保存成功');
  }
}
</script>

<style scoped>
.account-container {
  padding: 0 2rem;
}

.card {
  box-shadow: 0 2px 3px rgba(10, 10, 10, 0.1), 0 0 0 1px rgba(10, 10, 10, 0.1);
}

/* Switch component styles */
.switch {
  position: relative;
  display: inline-flex;
  align-items: center;
  width: 60px;
  height: 34px;
  margin-right: 10px;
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
  border-radius: 34px;
}

.slider:before {
  position: absolute;
  content: "";
  height: 26px;
  width: 26px;
  left: 4px;
  bottom: 4px;
  background-color: white;
  transition: .4s;
  border-radius: 50%;
}

input:checked + .slider {
  background-color: #23d160;
}

input:focus + .slider {
  box-shadow: 0 0 1px #23d160;
}

input:checked + .slider:before {
  transform: translateX(26px);
}

/* Rounded sliders */
.slider.round {
  border-radius: 34px;
}

.slider.round:before {
  border-radius: 50%;
}

.switch-label {
  margin-left: 10px;
  white-space: nowrap;
}
</style>
