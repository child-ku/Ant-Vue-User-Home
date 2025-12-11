<template>
  <div class="captcha-container">
    <a-input
      v-model:value="captcha"
      placeholder="验证码"
      style="width: 200px"
    >
      <template #prefix>
        <VerificationOutlined style="color: rgba(0, 133, 249, 0.25)" />
      </template>
    </a-input>
    <img
      :src="captchaUrl"
      alt="验证码"
      @click="refreshCaptcha"
      style="width: 100px; height: 48px; cursor: pointer; margin-left: 16px"
    />
  </div>
</template>

<script>
import { VerificationOutlined } from '@ant-design/icons-vue';
import { ref, onMounted } from 'vue';

export default {
  name: 'Captcha',
  components: { VerificationOutlined },
  props: {
    value: {
      type: String,
      default: ''
    }
  },
  emits: ['update:value'],
  setup(props, { emit }) {
    const captcha = ref(props.value);
    const captchaUrl = ref('');

    // 生成验证码
    const generateCaptcha = () => {
      // 这里可以使用后端接口生成验证码，前端暂时使用随机字符串
      const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
      let captchaStr = '';
      for (let i = 0; i < 4; i++) {
        captchaStr += chars.charAt(Math.floor(Math.random() * chars.length));
      }
      // 模拟生成验证码图片
      captchaUrl.value = `data:image/svg+xml;base64,${btoa(
        `<svg width="100" height="48" xmlns="http://www.w3.org/2000/svg">
          <rect width="100%" height="100%" fill="#f5f5f5" />
          <text x="50%" y="50%" text-anchor="middle" dominant-baseline="middle" font-size="24" fill="#1890ff">
            ${captchaStr}
          </text>
        </svg>`
      )}`;
      return captchaStr;
    };

    // 刷新验证码
    const refreshCaptcha = () => {
      generateCaptcha();
    };

    onMounted(() => {
      refreshCaptcha();
    });

    // 监听验证码输入变化
    captcha.value = props.value;
    const updateCaptcha = (value) => {
      captcha.value = value;
      emit('update:value', value);
    };

    return {
      captcha,
      captchaUrl,
      refreshCaptcha
    };
  }
};
</script>

<style scoped>
.captcha-container {
  display: flex;
  align-items: center;
}
</style>