
<template>
  <q-page class="q-pa-lg">
    <div class="page-container">
      <div class="text-center q-mb-lg">
        <div class="text-h4 text-weight-bold text-primary">
          Docker Quick Reference
        </div>

        <div class="text-subtitle1 text-grey-7 q-mt-sm">
          คู่มือคำสั่ง Docker และ Docker Compose เบื้องต้น
        </div>
      </div>

      <q-card flat bordered class="reference-card">
        <q-card-section class="bg-primary text-white">
          <div class="row items-center">
            <q-icon name="terminal" size="28px" class="q-mr-sm" />
            <div class="text-h6">Docker Commands</div>
          </div>
          <div class="text-caption">
            รวมคำสั่งที่ใช้จัดการ Docker Container และ Image
          </div>
        </q-card-section>

        <q-list separator>
          <q-item
            v-for="(item, index) in dockerCommands"
            :key="index"
            class="q-py-md"
          >
            <q-item-section avatar>
              <q-avatar color="blue-1" text-color="primary">
                {{ index + 1 }}
              </q-avatar>
            </q-item-section>

            <q-item-section>
              <q-item-label class="text-weight-bold">
                {{ item.title }}
              </q-item-label>

              <q-item-label caption class="q-mt-xs">
                {{ item.description }}
              </q-item-label>

              <div class="command-code q-mt-sm">
                {{ item.command }}
              </div>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card>

      <div class="text-center text-grey-7 q-mt-lg">
        <q-icon name="school" class="q-mr-xs" />
        Lab 1.1 - Quasar Frontend with Git, Docker and Docker Compose
      </div>
    </div>
  </q-page>
</template>

<script setup>
const dockerCommands = [
  {
    title: 'Build Docker Image',
    description: 'สร้าง Docker Image จาก Dockerfile ภายในโฟลเดอร์ frontend',
    command:
      'docker build -t my-quasar-frontend:latest -f frontend/Dockerfile ./frontend',
  },
  {
    title: 'Run Docker Container',
    description: 'สร้างและเปิดใช้งาน Container โดยเชื่อมพอร์ต 8080 กับพอร์ต 80',
    command:
      'docker run -d -p 8080:80 --name quasar-frontend my-quasar-frontend:latest',
  },
  {
    title: 'List Containers',
    description: 'แสดงรายการ Container ที่กำลังทำงานอยู่',
    command: 'docker ps',
  },
  {
    title: 'View Container Logs',
    description: 'ตรวจสอบ Log ของ Container เพื่อดูการทำงานและข้อผิดพลาด',
    command: 'docker logs quasar-frontend',
  },
  {
    title: 'Start with Docker Compose',
    description: 'สร้างและเริ่มต้นบริการทั้งหมดด้วย Docker Compose',
    command: 'docker compose up -d --build',
  },
  {
    title: 'Stop Docker Compose',
    description: 'หยุดและลบ Container และเครือข่ายที่สร้างโดย Compose',
    command: 'docker compose down',
  },
]
</script>

<style scoped>
.page-container {
  max-width: 900px;
  margin: 0 auto;
}

.reference-card {
  border-radius: 12px;
  overflow: hidden;
}

.command-code {
  background: #202b38;
  color: #8be9fd;
  padding: 12px;
  border-radius: 6px;
  font-family: monospace;
  font-size: 13px;
  overflow-wrap: anywhere;
  white-space: pre-wrap;
}
</style>
