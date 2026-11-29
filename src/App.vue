<template>
  <div class="total-container">
    <div class="top-container">
      <div class="top-inner-container">
        <div class="title">
          倒计时
        </div>
        <div class="contain">
          {{ time.toFixed(2) }}
        </div>
      </div>
      <div class="top-inner-container">
        <div class="title">
          单击次数
        </div>
        <div class="contain">
          {{ countPoint }}
        </div>
      </div>
      <div class="top-inner-container">
        <div class="title">
          命中次数
        </div>
        <div class="contain">
          {{ countHit }}
        </div>
      </div>
      <div class="top-inner-container">
        <div class="title">
          命中率
        </div>
        <div class="contain">
          {{ (hitRate * 100).toFixed(2) + '%' }}
        </div>
      </div>
      <div class="reset">
        <div class="button" @click="stopCount()">
          <img src="./svgs/refresh.svg" width="20"/>
          <div style="margin-left: 2.5px;">终止</div>
        </div>
      </div>
    </div>
    <div class="bottom-container">
      <div class="form" v-if="ifStarted == 0">
        <div class="title">鼠标定位训练仪</div>
        <div class="control">
          <div class="difficulty">
            <div class="text">标靶大小</div>
            <div class="buttons">
              <div :class=" whichDifficulty == 1 ? 'button-click' : 'button-common' " @click="whichDifficulty = 1">小</div>
              <div :class=" whichDifficulty == 2 ? 'button-click' : 'button-common' " @click="whichDifficulty = 2">中</div>
              <div :class=" whichDifficulty == 3 ? 'button-click' : 'button-common' " @click="whichDifficulty = 3">大</div>
            </div>
            <div class="target">
              <div :class="whichSize()"></div>
            </div>
          </div>
          <div class="time">
            <div class="text">总时长</div>
            <div class="buttons">
              <div :class=" whichTime == 1 ? 'button-click' : 'button-common' " @click="whichTime = 1">15</div>
              <div :class=" whichTime == 2 ? 'button-click' : 'button-common' " @click="whichTime = 2">30</div>
              <div :class=" whichTime == 3 ? 'button-click' : 'button-common' " @click="whichTime = 3">60</div>
            </div>
          </div>
        </div>
        <button class="start-button" @click="startCount()">开始训练</button>
      </div>
      <div class="stage" ref="stage" v-else-if="ifStarted == 1" @click="point()">
        <div :class="whichSize()" :style=" { left: targetX + 'px', top: targetY + 'px' } " @click="hitPoint()"></div>
      </div>
      <div class="result" v-else>
        <div class="expectation-text">命中期望</div>
        <div class="expectation-number">{{ expectation.toFixed(2) }}</div>
        <div class="back" @click="back()">返回</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { watch, nextTick, ref } from 'vue';

  let whichDifficulty = ref(3)
  let whichTime = ref(3)
  let time = ref(60)
  let countPoint = ref(0)
  let countHit = ref(0)
  let hitRate = ref(0)
  let expectation = ref(0)
  let ifCounting = ref(false)

  const stage = ref(null)
  let targetX = ref(0)
  let targetY = ref(0)

  let ifStarted = ref(0)

  watch(whichTime, (newValve, oldValue) => {
    if (newValve == 1) {
      time.value = 15
    } else if (newValve == 2) {
      time.value = 30
    } else {
      time.value = 60
    }
  })

  const countDown = () => {
    if (ifCounting.value == true) {
      if (time.value > 0) {
        setTimeout(() => {
          time.value -= 0.01
          countDown()
        }, 10)
      } else {
        stopCount()
      }
    }
  }

  const startCount = async () => {
    ifStarted.value = 1
    console.log(ifStarted.value)
    await nextTick()
    randomTarget()
    if (!ifCounting.value) {
      ifCounting.value = true
      countDown()
    }
  }

  const stopCount = () => {
    if (ifStarted.value == 1) {
      expectation.value = countHit.value * hitRate.value
      ifCounting.value = false
      ifStarted.value = 2
    }
  }

  const whichSize = () => {
    if (whichDifficulty.value == 1) {
      return "target-1"
    } else if (whichDifficulty.value == 2) {
      return "target-2"
    } else {
      return "target-3"
    }
  }

  const point = () => {
    countPoint.value++
    hitRate.value = countHit.value / countPoint.value
  }

  const hitPoint = () => {
    countHit.value++
    randomTarget()
  }

  const back = () => {
    ifCounting.value = false
    countPoint.value = 0
    countHit.value = 0
    hitRate.value = 0
    expectation.value = 0
    ifStarted.value = 0
    if (whichTime.value == 1) {
      time.value = 15
    } else if (whichTime.value == 2) {
      time.value = 30
    } else {
      time.value = 60
    }
  }

  const randomTarget = () => {
    let width = stage.value.getBoundingClientRect().width
    let height = stage.value.getBoundingClientRect().height

    let targetRadius = 0
    if (whichDifficulty.value == 1) {
      targetRadius = 28
    } else if ( whichDifficulty.value == 2 ) {
      targetRadius = 44
    } else {
      targetRadius = 64
    }

    targetX.value = Math.floor(Math.random() * ( width - targetRadius ) - targetRadius + 1 ) + targetRadius
    targetY.value = Math.floor(Math.random() * ( height - targetRadius ) - targetRadius + 1 ) + targetRadius
  }
</script>

<style scoped>

  .total-container {
    width: 100%;
    height: 100vh;
    background-color: #12151A;
    display: flex;
    flex-direction: column;
    align-items: center;

    .top-container {
      /* border: 1px white solid; */
      width: 95%;
      height: 10vh;
      margin-top: 2vh;
      display: flex;
      justify-content: space-between;
      align-items: center;

      .top-inner-container {
        border: 1px #262B33 solid;
        width: calc(18vw - 16px);
        height: calc(100% - 16px);
        padding: 8px;
        background-color: #191C21;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        align-items: start;

        .title {
          width: 100%;
          font-size: 2vh;
          color: #A9B0BA;
        }

        .contain {
          width: 100%;
          font-size: 3.25vh;
          color: white;
        }
      }

      .reset {
        width: 10vw;
        height: 100%;
        display: flex;
        justify-content: center;
        align-items: end;

        .button {
          width: 10vw;
          height: 4vh;
          border-radius: 8px;
          display: flex;
          justify-content: center;
          align-items: center;
          border: 1px solid #262B33;
          background-color: #C6F432;
          color: black;
          font-size: 1vw;
          cursor: pointer;
        }
      }
    }

    .bottom-container {
      border: 1px #3D4042 dashed;
      width: 95%;
      height: 85vh;
      margin-top: 2vh;
      background-color: #0D1013;

      .form {
        width: 100%;
        height: 100%;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;

        .title {
          font-size: 3vw;
          color: #C6F432;
        }
        
        .control {
          /* border: 1px solid white; */
          width: 100%;
          height: 25vh;
          color: white;
          display: flex;
          flex-direction: column;
          justify-content: space-around;
          align-items: start;

          .difficulty {
            /* border: 1px solid red; */
            /* width: 100%; */
            height: 10vh;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-left: 30vw;

            .text {
              width: 4.5vw;
              color: #A9B0BA;
              font-size: 1vw;
            }

            .buttons {
              width: 24vw;
              height: 7.5vh;
              display: flex;
              justify-content: space-between;
              align-items: center;
              margin-left: 1.5vw;

              .button-common {
                width: 8vw;
                height: 100%;
                display: flex;
                justify-content: center;
                align-items: center;
                border: 1px solid #262B33;
                background-color: #1B1E23;
                color: white;
                font-size: 1vw;
                cursor: pointer;
              }

              .button-click {
                width: 8vw;
                height: 100%;
                display: flex;
                justify-content: center;
                align-items: center;
                border: 1px solid #262B33;
                background-color: #C6F432;
                color: black;
                font-size: 1vw;
                cursor: pointer;
              }
            }

            .target {
              width: 72px;
              height: 72px;
              display: flex;
              justify-content: center;
              align-items: center;
              margin-left: 1.5vw;

              .target-1 {
                width: 28px;
                height: 28px;
                background-color: #C6F432;
                border: 2px solid #143827;
                border-radius: 50%;
              }

              .target-2 {
                width: 44px;
                height: 44px;
                background-color: #C6F432;
                border: 3px solid #143827;
                border-radius: 50%;
              }

              .target-3 {
                width: 64px;
                height: 64px;
                background-color: #C6F432;
                border: 4px solid #143827;
                border-radius: 50%;
              }
            }
          }

          .time {
            /* border: 1px solid red; */
            /* width: 100%; */
            height: 10vh;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-left: 30vw;

            .text {
              width: 4.5vw;
              color: #A9B0BA;
              font-size: 1vw;
            }

            .buttons {
              width: 18vw;
              height: 6vh;
              display: flex;
              justify-content: space-between;
              align-items: center;
              margin-left: 1.5vw;

              .button-common {
                width: 6vw;
                height: 100%;
                display: flex;
                justify-content: center;
                align-items: center;
                border: 1px solid #262B33;
                background-color: #1B1E23;
                color: white;
                font-size: 1vw;
                cursor: pointer;
              }

              .button-click {
                width: 6vw;
                height: 100%;
                display: flex;
                justify-content: center;
                align-items: center;
                border: 1px solid #262B33;
                background-color: #C6F432;
                color: black;
                font-size: 1vw;
                cursor: pointer;
              }
            }
          }
        }

        .start-button {
          border: none;
          border-radius: 8px;
          width: 8vw;
          height: 5vh;
          background-color: #C6F432;
          font-size: 2vh;
          margin-top: 8px;
          cursor: pointer;
        }
      }

      .stage {
        width: 100%;
        height: 100%;
        position: relative;
        cursor: crosshair;

        .target-1 {
          width: 28px;
          height: 28px;
          background-color: #C6F432;
          border: 2px solid #143827;
          border-radius: 50%;
          position: absolute;
        }

        .target-2 {
          width: 44px;
          height: 44px;
          background-color: #C6F432;
          border: 3px solid #143827;
          border-radius: 50%;
          position: absolute;
        }

        .target-3 {
          width: 64px;
          height: 64px;
          background-color: #C6F432;
          border: 4px solid #143827;
          border-radius: 50%;
          position: absolute;
        }
      }

      .result {
        width: 100%;
        height: 100%;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;

        .expectation-text {
          color: #A9B0BA;
          font-size: 1vw;
        }

        .expectation-number {
          font-size: 3vw;
          color: #C6F432;
        }

        .back {
          border: none;
          border-radius: 8px;
          width: 5vw;
          height: 4vh;
          background-color: #C6F432;
          font-size: 2vh;
          margin-top: 12px;
          display: flex;
          justify-content: center;
          align-items: center;
          cursor: pointer;
        }
      }
    }
  }

</style>
