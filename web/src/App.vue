<script setup lang="ts">const modules = ["安全扫描", "依赖报告", "dry-run 清理", "原子修复", "备份与回滚"]</script>
<template><main><h1>前端项目代码运维 CLI</h1><ul><li v-for="item in modules" :key="item">{{ item }}</li></ul></main></template>
<style>body{font-family:system-ui;background:#f5f7fb}main{max-width:900px;margin:3rem auto;background:white;padding:2rem;border-radius:16px}</style>
