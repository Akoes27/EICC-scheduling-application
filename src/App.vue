
  <script setup lang="ts">
  // import HelloWorld from './components/HelloWorld.vue'
  import { Schedule, type Student, type Teacher} from "./builder/algorithm.ts";
  import {analyze, parse} from "./builder/app.ts"
  
  import {handleError, ref} from "vue"
import { getSections } from "./builder/section_builder.ts";



  const csvContent = ref<string | null>(null)

  const schedule = ref<Schedule>(Schedule.blank())

  const students = ref<Student[]>([])
  const teachers = ref<Teacher[]>([])
  const numTrials = ref<number>()
  const goalFitness = ref<number>()

  const startingHue:number = Math.random() * 360;
  let scheduleExists = false;

  function improveAlgorithm(){
    if (scheduleExists){

      schedule.value.improve(getSections(students.value, teachers.value, 30), students.value, goalFitness.value || 0.5, numTrials.value || 999)
      schedule.value = schedule.value
    }
    
    else
  alert("Please generate a schedule first")
  }

  function runAlgorithm(){
    scheduleExists = true
    if (!csvContent.value){
      console.error("Attempted to run algorithm on no data")
      return
    }
    if (students.value.length === 0){
      console.error("Attempted to run algorithm on no students")
      return
    }
    if (teachers.value.length === 0){
      console.error("Attempted to run algorithm on no teachers")
      return
    }
    try {
      
      schedule.value = analyze(students.value, teachers.value);
    } catch (error) {
      console.error("Error computing algorithm:", error)
    }
    
  }

  

  function getCourseColor(courseId:number) {
  const shift = -60;
  const hue = ((Math.floor(courseId / 1000) * 40) + Math.round(courseId % 1000 / 1000 * 10) +shift) % 360

  return `hsl(${hue}, 60%, 85%)`;
}

async function handleFileUpload(event: Event) {
  const target = event.target as HTMLInputElement
  if (!target.files || target.files.length === 0) return

  const file = target.files[0]
  
  try {
    csvContent.value = await file.text()


    //schedule = main(csvContent)
    console.log("CSV file read successfully:", schedule)
    let tmep = parse(csvContent.value)
    students.value = tmep[0]
    teachers.value = tmep[1] || []
  } catch (error) {
    console.error("Error reading or processing CSV file:", error)
  }
}



</script>

<template>


<div class="display-title">
  <h1 class="title-element-big">Scheduling Algorithm</h1>
  <p1>A Comprehensive Scheduling Application Adjusted for Central Catholic Systems</p1>
</div>

<div class="display-logo">
  <img src="./assets/eicc-logo.jpg" alt="EICC 3 logo" id="eicc-logo">
</div>

<div>
  <label>.csv file goes here:</label>
  <input type="file" @change="(e) => handleFileUpload(e)" accept=".csv" placeholder="input file here" class="input"/>
  <p>fitness score: {{schedule.fitness}}</p>
  <p>num students: {{students.length}}</p>
  <p>Input Target Fitness:<input type="number" placeholder="0.5" v-model="goalFitness"></p>
  <p>Input Maximum Trials:<input type="number" placeholder="999" v-model="numTrials"></p>
</div>

<div>
  <div>
    <button v-on:click="runAlgorithm">Compute schedule</button>
    <button v-on:click="improveAlgorithm">Improve Schedule</button>
  </div>
  <span></span> 
  <div class="container" v-if="schedule?.masterSchedule">
    <table class="schedule">
      <!-- Outer loop iterates over each row -->
      <tr v-for="(row, rowIndex) in schedule.masterSchedule" :key="rowIndex" class="schedule_row">
        <!-- Inner loop iterates over items in the current row -->
        <td v-for="(item, colIndex) in row" :key="`${rowIndex}-${colIndex}`" class="schedule_item" :style="item?.course[0]?.id ? { '--section-color': getCourseColor(item.course[0].id) } : null">
          {{ `[id:${item.course[0].id}, teacher:${item.teacher[0].name}]`}}
          
        </td>
      </tr>
    </table>
  </div>
</div>
</template>