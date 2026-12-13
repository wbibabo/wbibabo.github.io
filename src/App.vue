<template>
  <div class="navbar navbar-expand-lg navbar-dark bg-dark">
    <span class="navbar-brand">wbibabo个人主页</span>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent"
      aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarSupportedContent">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item">
          <a class="nav-link active" aria-current="page" href="#">主页</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="https://github.com/wbibabo" target="_blank" rel="noopener noreferrer">Github</a>
        </li>
      </ul>
    </div>
  </div>
  <div class="d-flex flex-column gap-4 m-3">
    <section class="d-flex flex-column align-items-center justify-content-center bg-dark text-light mh-200px">
      <h1 class="text-center">wbibabo</h1>
      <p class="text-center">一个热爱前端的初中生</p>
    </section>
    <section class="d-flex flex-column flex-md-row">
      <div class="card flex-grow-1">
        <div class="card-header text-center">技术栈</div>
        <ul class="list-group">
          <li class="list-group-item">
            <div class="d-flex">
              <span style="flex: 1;">Vue</span>
              <div class="progress w-100" style="flex: 4;" role="progressbar" aria-valuenow="0" aria-valuemin="0"
                aria-valuemax="100">
                <div class="progress-bar" style="width: 60%"></div>
              </div>
            </div>
          </li>
          <li class="list-group-item">
            <div class="d-flex">
              <span style="flex: 1;">React</span>
              <div class="progress w-100" style="flex: 4;" role="progressbar" aria-valuenow="0" aria-valuemin="0"
                aria-valuemax="100">
                <div class="progress-bar" style="width: 40%"></div>
              </div>
            </div>
          </li>
          <li class="list-group-item">
            <div class="d-flex">
              <span style="flex: 1;">NodeJS(后端)</span>
              <div class="progress w-100" style="flex: 4;" role="progressbar" aria-valuenow="0" aria-valuemin="0"
                aria-valuemax="100">
                <div class="progress-bar" style="width: 30%"></div>
              </div>
            </div>
          </li>
        </ul>
        <div class="card-header text-center">编程语言</div>
        <ul class="list-group">
          <li class="list-group-item">
            <div class="d-flex">
              <span style="flex: 1;">TypeScript</span>
              <div class="progress w-100" style="flex: 4;" role="progressbar" aria-valuenow="0" aria-valuemin="0"
                aria-valuemax="100">
                <div class="progress-bar" style="width: 40%"></div>
              </div>
            </div>
          </li>
          <li class="list-group-item">
            <div class="d-flex">
              <span style="flex: 1;">C++</span>
              <div class="progress w-100" style="flex: 4;" role="progressbar" aria-valuenow="0" aria-valuemin="0"
                aria-valuemax="100">
                <div class="progress-bar" style="width: 5%"></div>
              </div>
            </div>
          </li>
          <li class="list-group-item">
            <div class="d-flex">
              <span style="flex: 1;">C#</span>
              <div class="progress w-100" style="flex: 4;" role="progressbar" aria-valuenow="0" aria-valuemin="0"
                aria-valuemax="100">
                <div class="progress-bar" style="width: 1%"></div>
              </div>
            </div>
          </li>
        </ul>
      </div>
    </section>
    <section class="d-flex flex-column">
      <h2 class="text-center">作品集</h2>
      <div class="d-flex flex-smx-column align-items-smx-center align-items-start justify-content-start gap-2 flex-wrap">
        <div class="card w-smx-100 text-smx-center w-upSmx-16rm">
          <div class="card-header">
            <h5 class="card-title">ScoreManager积分管理</h5>
          </div>
          <div class="card-body">
            <p class="card-text">一个基于Vue3和Electron的积分管理桌面应用，使用SQLite数据库。</p>
            <a href="https://github.com/wbibabo/ScoreManager" class="btn btn-primary">项目主页</a>
          </div>
        </div>
        <div class="card w-smx-100 text-smx-center w-upSmx-16rm">
          <div class="card-header">
            <h5 class="card-title">nbpl你被骗了</h5>
          </div>
          <div class="card-body">
            <p class="card-text">我的第一个.Net应用，也是刚开始了解.Net的项目。</p>
            <a href="https://github.com/wbibabo/nbpl" class="btn btn-primary">项目主页</a>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
<script setup lang="ts">
import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap/dist/js/bootstrap.bundle.min.js'
import '@popperjs/core'
</script>
<style>
.mh-200px {
  min-height: 200px;
}
@media (max-width: 630px) {
  .flex-smx-column {
    flex-direction: column !important;
  }
  .align-items-smx-center {
    align-items: stretch !important;
  }
  .w-smx-100 {
    width: 100% !important;
  }.text-smx-center {
    text-align: center !important;
  }
}@media (min-width: 630px) {
  .w-upSmx-16rm {
    width: 16rem !important;
  }
}
</style>