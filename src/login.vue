<template>
    <div class="main-wrapper">
        <h1>สมัครสมาชิก</h1>
        <form @submit="alert_data">
          <div class="form-group">
            <label>ชื่อ:</label>
            <input type="text" v-model="name_box" placeholder="กรอกชื่อ"/>
          </div>
          <div class="form-group">
            <label>นามสกุล:</label>
            <input type="text" v-model="surname_box" placeholder="กรอกนามสกุล"/>
          </div>
          <div class="form-group">
            <label>เพศ:</label>
            <label>
                <input type="radio" v-model="sex" value="male">ชาย
            </label>

             <label>
                <input type="radio" v-model="sex" value="female">หญิง
            </label>
           <div class="form-group">
    <label>งานอดิเรก</label>
    <div>
        <label>
            <input type="checkbox" v-model="hobby" value="ดูดหมา"> ดูดหมา
        </label>
        <label>
            <input type="checkbox" v-model="hobby" value="เกาแมว"> เกาแมว
        </label>
    </div>
</div>
          <div class="form-group">
               <label>การเดินทางมาโรงเรี่ยน</label>
                <select v-model="dest" >
                    <option value="">กรุณเลือก</option>
                    <option value="walk">เดินขี่คอเพื่อนมา</option>
                    <option value="Rode an elephant to liberate Ayutthaya">ขี่ช้างไปกู้กรุงศรี</option>
                    <option value="Grab">ค่ารถโหด</option>
                </select>

          </div>
          </div>
            <div class="form-group">
                <button type="submit">Click</button>

            </div>

        </form> 
         <div>
            <div>
                <label>ชื่อ:<input type="text" v-model="name_box"/> </label>
            </div>
             <div>
                <label>นามสกุล:<input type="text" v-model="surname_box"/> </label>
            </div>
            <div>
                <label>เพศ:{{ sex }}</label>
            </div>
             <div>
                <label for>งานอดิเรก:{{ hobby }}</label>
            </div>
            <div>
                <label for>การเดินทางมาโรงเรี่ยน:{{ dest }}</label>
            </div>
         </div>



    </div>
</template>
<script setup>
//เขียนโปรแกรม แบบ javascript
import { ref } from 'vue';
const name_box = ref('');
const surname_box = ref('');
const sex = ref ('');
const hobby = ref([]);
const dest =ref ('');
const alert_data = () => {
alert(`ยินดีต้อนรับ คุณ ${name_box.value} ${surname_box.value}\nเพศ: ${sex.value}\nงานอดิเรก: ${hobbyList || 'ไม่มี'}\nปลายทาง: ${dest.value}`);
};

</script>
<style scoped>
/*ตกแต่ง frontend ใช้ css */
.main-wrapper {
    width: 1200px;
    margin: 40px auto;
    padding: 30px;
    background-color: #f4f7f6;
    /* สีเทาอ่อนอมฟ้า สบายตา */
    border-radius: 12px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
    font-family: sans-serif;
}

้้h1 {
    font-size: larger;
    color: brown;
}
.form-group{
    margin-bottom: 15px;
}
</style>