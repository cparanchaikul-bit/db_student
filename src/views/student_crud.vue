<template>
  <div class="container mt-4">
    <h2 class="mb-3">รายชื่อนักเรียน</h2>
    
    <div class="mb-3">
      <button class="btn btn-primary" @click="openAddModal">
        Add <i class="bi bi-plus-circle"></i>
      </button>
    </div>

    <table class="table table-bordered table-striped">
      <thead class="table-primary">
        <tr>
          <th>ID</th>
          <th>ชื่อ</th>
          <th>นามสกุล</th>
          <th>เบอร์โทร</th>
          <th>อีเมล</th>
          <th>จัดการ</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="student in students" :key="student.student_id">
          <td>{{ student.student_id }}</td>
          <td>{{ student.first_name }}</td>
          <td>{{ student.last_name }}</td>
          <td>{{ student.phone }}</td>
          <td>{{ student.email }}</td>
          <td>
            <button class="btn btn-warning btn-sm" @click="openEditModal(student)">
              แก้ไข
            </button>
            |
            <button class="btn btn-danger btn-sm" @click="deleteStudent(student.student_id)">
              ลบ
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <div v-if="loading" class="text-center"><p>กำลังโหลดข้อมูล...</p></div>
    <div v-if="error" class="alert alert-danger">{{ error }}</div>

    <div class="modal fade" id="editModal" tabindex="-1">
      <div class="modal-dialog">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title">{{ isEditMode ? "แก้ไขข้อมูลนักเรียน" : "เพิ่มนักเรียนใหม่" }}</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body">
            <form @submit.prevent="saveStudent">
              <div class="mb-3">
                <label class="form-label">ชื่อ</label>
                <input v-model="editStudent.first_name" type="text" class="form-control" required>
              </div>
              <div class="mb-3">
                <label class="form-label">นามสกุล</label>
                <input v-model="editStudent.last_name" type="text" class="form-control" required>
              </div>
              <div class="mb-3">
                <label class="form-label">เบอร์โทร</label>
                <input v-model="editStudent.phone" type="text" class="form-control" required>
              </div>
              <div class="mb-3">
                <label class="form-label">อีเมล</label>
                <input v-model="editStudent.email" type="email" class="form-control" required>
              </div>
             
              <button type="submit" class="btn btn-success w-100">
                {{ isEditMode ? "บันทึกการแก้ไข" : "เพิ่มนักเรียน" }}
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script>
import { ref, onMounted } from "vue";

export default {
  name: "StudentList",
  setup() {
    const students = ref([]); // ใช้ชื่อพหูพจน์
    const loading = ref(true);
    const error = ref(null);
    const editStudent = ref({}); // เก็บข้อมูลนักเรียนที่กำลังแก้ไข
    const isEditMode = ref(false);
    let editModal = null;

    const fetchStudents = async () => {
      try {
        const response = await fetch("http://localhost/project_crud/php_api/student_crud.php");
        const result = await response.json();

        if (result.success) {
          students.value = result.data;
        } else {
          error.value = result.message;
        }
      } catch (err) {
        error.value = "ไม่สามารถเชื่อมต่อ API ได้: " + err.message;
      } finally {
        loading.value = false;
      }
    };

    onMounted(() => {
      fetchStudents();
      const modalEl = document.getElementById("editModal");
      if (window.bootstrap) {
        editModal = new window.bootstrap.Modal(modalEl);
      }
    });

    // ✅ เปิด Modal เพิ่มนักเรียนใหม่
    const openAddModal = () => {
      isEditMode.value = false;
      editStudent.value = {
        first_name: "",
        last_name: "",
        phone: "",
        email: ""
      };
      editModal.show();
    };

    // ✅ เปิด Modal แก้ไขนักเรียน
    const openEditModal = (studentData) => {
      isEditMode.value = true;
      // ใช้ spread operator เพื่อไม่ให้ข้อมูลในตารางเปลี่ยนทันทีขณะพิมพ์
      editStudent.value = { ...studentData };
      editModal.show();
    };

    // ✅ บันทึกข้อมูล (POST สำหรับเพิ่ม / PUT สำหรับแก้ไข)
    const saveStudent = async () => {
      const url = "http://localhost/project_crud/php_api/student_crud.php";
      const method = isEditMode.value ? "PUT" : "POST";

      try {
        const response = await fetch(url, {
          method,
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(editStudent.value)
        });

        const result = await response.json();

        if (result.success) {
          alert(result.message);
          fetchStudents(); // โหลดข้อมูลใหม่
          editModal.hide();
        } else {
          alert(result.message);
        }
      } catch (err) {
        alert("เกิดข้อผิดพลาด: " + err.message);
      }
    };

    // ✅ ลบข้อมูลนักเรียน
    const deleteStudent = async (id) => {
      if (!confirm("คุณต้องการลบข้อมูลนักเรียนคนนี้ใช่หรือไม่?")) return;
      try {
        const response = await fetch("http://localhost/project_crud/php_api/student_crud.php", {
          method: "DELETE",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ student_id: id })
        });
        const result = await response.json();
        if (result.success) {
          // กรองข้อมูลออกโดยไม่ต้องโหลดหน้าใหม่
          students.value = students.value.filter(s => s.student_id !== id);
          alert(result.message);
        } else {
          alert(result.message);
        }
      } catch (err) {
        alert("เกิดข้อผิดพลาด: " + err.message);
      }
    };

    return {
      students,
      loading,
      error,
      editStudent,
      isEditMode,
      openAddModal,
      openEditModal,
      saveStudent,
      deleteStudent
    };
  }
};
</script>