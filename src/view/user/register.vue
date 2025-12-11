<template>
  <div class="register-container">
    <a-modal
      v-model:visible="visible"
      title="注册"
      :footer="null"
      width="500px"
    >
      <a-form
        :model="formState"
        :rules="rules"
        ref="registerForm"
        layout="vertical"
      >
        <a-form-item
          name="username"
          label="用户名"
        >
          <a-input
            v-model:value="formState.username"
            placeholder="请输入用户名"
          />
        </a-form-item>
        <a-form-item
          name="password"
          label="密码"
        >
          <a-input-password
            v-model:value="formState.password"
            placeholder="请输入密码"
          />
        </a-form-item>
        <a-form-item
          name="confirmPassword"
          label="确认密码"
        >
          <a-input-password
            v-model:value="formState.confirmPassword"
            placeholder="请确认密码"
          />
        </a-form-item>
        <a-form-item
          name="email"
          label="邮箱"
        >
          <a-input
            v-model:value="formState.email"
            placeholder="请输入邮箱"
          />
        </a-form-item>
        <a-form-item
          name="captcha"
          label="验证码"
        >
          <a-row :gutter="16">
            <a-col :span="16">
              <a-input
                v-model:value="formState.captcha"
                placeholder="请输入验证码"
              />
            </a-col>
            <a-col :span="8">
              <a-image
                :src="captchaUrl"
                @click="refreshCaptcha"
                style="cursor: pointer"
              />
            </a-col>
          </a-row>
        </a-form-item>
        <a-form-item>
          <a-button type="primary" block @click="onSubmit">
            注册
          </a-button>
        </a-form-item>
        <a-form-item>
          <a-button block @click="showLoginModal">
            已有账号？去登录
          </a-button>
        </a-form-item>
      </a-form>
    </a-modal>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { message } from 'ant-design-vue'

const visible = ref(false)
const captchaUrl = ref('')
const captchaText = ref('')
const formState = reactive({
  username: '',
  password: '',
  confirmPassword: '',
  email: '',
  captcha: ''
})

const rules = {
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 3, max: 20, message: '用户名长度在3到20个字符', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
    { min: 6, max: 20, message: '密码长度在6到20个字符', trigger: 'blur' }
  ],
  confirmPassword: [
    { required: true, message: '请确认密码', trigger: 'blur' },
    { validator: (rule, value) => {
      if (!value || formState.password === value) {
        return Promise.resolve()
      }
      return Promise.reject(new Error('两次输入密码不一致'))
    }, trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入有效的邮箱地址', trigger: 'blur' }
  ],
  captcha: [
    { required: true, message: '请输入验证码', trigger: 'blur' },
    { min: 4, max: 4, message: '验证码长度为4个字符', trigger: 'blur' }
  ]
}

const refreshCaptcha = () => {
  // 生成随机验证码
  const chars = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'
  let captcha = ''
  for (let i = 0; i < 4; i++) {
    captcha += chars.charAt(Math.floor(Math.random() * chars.length))
  }
  captchaText.value = captcha
  captchaUrl.value = `data:image/svg+xml;base64,${btoa(`<svg width="100" height="40" xmlns="http://www.w3.org/2000/svg"><rect width="100" height="40" fill="#f0f0f0"/><text x="20" y="25" font-size="20" font-family="Arial" fill="#333">${captcha}</text></svg>`)}`
}

const onSubmit = () => {
  // 验证验证码
  if (formState.captcha.toUpperCase() !== captchaText.value) {
    message.error('验证码错误')
    refreshCaptcha()
    return
  }
  // 模拟注册
  message.success('注册成功')
  visible.value = false
}

const showLoginModal = () => {
  visible.value = false
  // 这里可以添加跳转到登录页面的逻辑
}

const showModal = () => {
  visible.value = true
  refreshCaptcha()
}

defineExpose({
  showModal
})
</script>

<style scoped>
.register-container {
  padding: 20px;
}
</style>