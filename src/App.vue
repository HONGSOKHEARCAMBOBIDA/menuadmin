<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'
import { ElMessage, ElMessageBox } from 'element-plus'
const API           = 'https://sheetdb.io/api/v1/zduompzdvvrp5'
const CLOUD_NAME    = 'dy7bkdhlp'  
const UPLOAD_PRESET = 'digitalmenu'

const menus       = ref([])
const loading     = ref(false)
const saving      = ref(false)
const sidebarOpen = ref(false)
const searchQuery = ref('')
const editingId   = ref(null)
const imageFile   = ref(null)
const imagePreview= ref('')

const form = ref({ name: '', price: '' })

const filteredMenus = computed(() =>
  menus.value.filter(m =>
    m.name?.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
)

const isEditing = computed(() => !!editingId.value)

const getMenus = async () => {
  loading.value = true
  try {
    const res = await axios.get(API)
    menus.value = res.data
  } catch {
    ElMessage.error('Failed to load menus')
  } finally {
    loading.value = false
  }
}

const uploadImage = async () => {
  if (!imageFile.value) return ''
  const fd = new FormData()
  fd.append('file', imageFile.value)
  fd.append('upload_preset', UPLOAD_PRESET)
  const res = await axios.post(
    `https://api.cloudinary.com/v1_1/${CLOUD_NAME}/image/upload`, fd
  )
  return res.data.secure_url
}


const chooseImage = (e) => {
  const file = e.target.files[0]
  if (!file) return
  imageFile.value = file
  imagePreview.value = URL.createObjectURL(file)
}

const resetForm = () => {
  form.value     = { name: '', price: '' }
  imageFile.value  = null
  imagePreview.value = ''
  editingId.value  = null
}

const editMenu = (item) => {
  editingId.value    = item.id
  form.value.name    = item.name
  form.value.price   = item.price
  imagePreview.value = item.image || ''
  imageFile.value    = null         
  sidebarOpen.value  = true          
}

const saveMenu = async () => {
  if (!form.value.name.trim()) {
    ElMessage.warning('Please enter a menu name')
    return
  }
  saving.value = true
  try {
    let imageUrl = ''

    if (imageFile.value) {
      imageUrl = await uploadImage()
    }

    if (isEditing.value) {
      const oldItem = menus.value.find(m => String(m.id) === String(editingId.value))

      await axios.patch(`${API}/id/${editingId.value}`, {
        data: {
          name:  form.value.name,
          price: form.value.price,
          image: imageUrl || (oldItem ? oldItem.image : ''),
        },
      })
      ElMessage.success('Menu updated!')
    } else {
      await axios.post(API, {
        data: {
          id:    Date.now(),
          name:  form.value.name,
          price: form.value.price,
          image: imageUrl,
        },
      })
      ElMessage.success('Menu saved!')
    }

    resetForm()
    await getMenus()
  } catch (err) {
    console.error(err)
    ElMessage.error('Something went wrong')
  } finally {
    saving.value = false
  }
}

const deleteMenu = async (id) => {
  try {
    await ElMessageBox.confirm(
      'Are you sure you want to delete this item?',
      'Delete Menu',
      { confirmButtonText: 'Delete', cancelButtonText: 'Cancel', type: 'warning' }
    )
    await axios.delete(`${API}/id/${id}`)
    ElMessage.success('Deleted')
    await getMenus()
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('Delete failed')
  }
}

onMounted(getMenus)
</script>

<template>
  <div class="admin-shell">
    <header class="topbar">
      <!-- <div class="topbar-left">
        <button class="hamburger" @click="sidebarOpen = !sidebarOpen">
          <span></span><span></span><span></span>
        </button>
      </div> -->
      <div class="topbar-right">
        <el-input
          v-model="searchQuery"
          placeholder="Search menu…"
          prefix-icon="Search"
          clearable

        />
        <span class="badge">{{ filteredMenus.length }} items</span>
      </div>
      <el-button type="success" plain @click="resetForm(); sidebarOpen = true">
        បន្ថែមថ្មី
      </el-button>
    </header>
    <div class="admin-body">
      <div
        class="sidebar-overlay"
        :class="{ active: sidebarOpen }"
        @click="sidebarOpen = false"
      />

      <!-- ── Sidebar / Form Panel ──────────────────────── -->
      <aside class="sidebar" :class="{ open: sidebarOpen }">
        <div class="sidebar-header">
          <h2>{{ isEditing ? 'កែប្រែ' : 'បន្ថែមថ្មី' }}</h2>
          <button class="close-btn" @click="sidebarOpen = false">✕</button>
        </div>

        <div class="form-body">
          <div class="image-upload-area" @click="$refs.fileInput.click()">
            <img
              v-if="imagePreview"
              :src="imagePreview"
              class="preview-img"
              alt="preview"
            />
            <div v-else class="upload-placeholder">
              <el-tag type="primary">ជ្រេីសរេីសរូបភាព</el-tag>
            </div>
            <input
              ref="fileInput"
              type="file"
              accept="image/*"
              hidden
              @change="chooseImage"
            />
          </div>

          <div >
            <el-text tag="b" style="color: black;">ឈ្មោះ</el-text>
            <el-input
              v-model="form.name"
              placeholder="បុកល្ហុង"
              size="large"
            />
          </div>

          <div >
             <el-text tag="b" style="color: black;">តម្លៃ (រៀល)</el-text>
            <el-input
              v-model="form.price"
              placeholder="e.g. 12.99"
              size="large"
            >
             
            </el-input>
          </div>

          <div class="form-actions">
            <el-button
              type="primary"
              size="large"
              :loading="saving"
              @click="saveMenu"
            >
              {{ isEditing ? 'កែប្រែ' : 'បន្ថែមថ្មី' }}
            </el-button>
          </div>

        </div>
      </aside>
      <main class="main-content">
        <div v-if="loading" class="loader-wrap">
          <el-skeleton :rows="3" animated />
        </div>
        <div v-else-if="filteredMenus.length === 0" class="empty-state">
          <p>គ្មានទិន្ន័យ</p>
        </div>
        <div v-else class="menu-grid">
          <div
            v-for="item in filteredMenus"
            :key="item.id"
            class="menu-card"
          >
            <div class="card-img-wrap">
              <img
                v-if="item.image"
                :src="item.image"
                :alt="item.name"
                class="card-img"
              />
              <div v-else class="card-img-placeholder">🍽</div>
            </div>


              <div class="p-3">
                <el-text tag="b" style="color: black;">{{ item.name }}</el-text>
              </div>
             <div class="p-3">
               <el-text tag="b" style="color: black;">{{ Number(item.price).toFixed(2) }} ៛</el-text>

             </div>

            <div class="card-actions">
              <el-button
                type="warning"
                plain
                size="large"
                @click="editMenu(item)"
              >
                កែប្រែ
              </el-button>
              <el-button
                type="danger"
                plain
                size="large"
                @click="deleteMenu(item.id)"
              >
                លុប
              </el-button>
            </div>
          </div>
        </div>

      </main>
    </div>
  </div>
</template>

<style scoped>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg:        #0f1117;
  --surface:   #1a1d27;
  --surface2:  #22263a;
  --border:    #2e3249;
  --accent:    #f5a623;
  --accent2:   #e05c5c;
  --text:      #e8eaf6;
  --muted:     #7b82b0;
  --radius:    14px;
  --sidebar-w: 320px;
  --topbar-h:  60px;
  --font:      'DM Sans', sans-serif;
}

@import url('https://fonts.googleapis.com/css2?family=Moul&family=Siemreap&display=swap');
.admin-shell {
  font-family: "Siemreap", sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.topbar {
  height: var(--topbar-h);
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  position: sticky;
  top: 0;
  z-index: 100;
  gap: 12px;
}
.topbar-left  { display: flex; align-items: center; gap: 14px; }
.topbar-right { display: flex; align-items: center; gap: 12px; flex: 1; justify-content: flex-end; }

.brand        { display: flex; align-items: center; gap: 8px; }
.brand-icon   { font-size: 22px; }
.brand-name   { font-size: 18px; font-weight: 700; letter-spacing: -0.5px; color: var(--accent); }

.hamburger {
  background: none; border: none; cursor: pointer;
  display: flex; flex-direction: column; gap: 5px; padding: 4px;
}
.hamburger span {
  display: block; width: 22px; height: 2px;
  background: var(--text); border-radius: 2px;
  transition: 0.3s;
}

.search-input { max-width: 260px; }
.search-input :deep(.el-input__wrapper) {
  background: var(--surface2);
  border-color: var(--border);
  box-shadow: none;
}
.search-input :deep(.el-input__inner) { color: var(--text); }

.badge {
  background: var(--accent);
  color: #000;
  font-size: 11px;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 20px;
  white-space: nowrap;
}

.admin-body {
  display: flex;
  flex: 1;
  position: relative;
  overflow: hidden;
}

.sidebar-overlay {
  display: none;
  position: fixed; inset: 0;
  background: #ffffff;
  z-index: 149;
}
.sidebar-overlay.active { display: block; }

.sidebar {
  border-right: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  transition: transform 0.3s ease;
}

.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 20px 16px;
  border-bottom: 1px solid var(--border);
}
.sidebar-header h2 { font-size: 17px; font-weight: 700; }

.close-btn {
  background: none; border: none;
  color: var(--muted); cursor: pointer;
  font-size: 16px; line-height: 1;
  padding: 4px 8px;
  border-radius: 6px;
  display: none;         /* shown on mobile */
}

.form-body {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 18px;
  overflow-y: auto;
  flex: 1;
}

/* Image upload */
.image-upload-area {
  border: 2px dashed var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  cursor: pointer;
  height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: border-color 0.2s;
  background: var(--surface2);
}
.image-upload-area:hover { border-color: var(--accent); }
.preview-img { width: 100%; height: 100%; object-fit: cover; }
.upload-placeholder { text-align: center; color: var(--muted); }
.upload-icon { font-size: 32px; display: block; margin-bottom: 8px; }
.upload-placeholder p { font-size: 13px; }


/* Buttons */
.form-actions { display: flex; flex-direction: column; gap: 10px; margin-top: 4px; }
.btn-save { width: 100%; font-weight: 700; background: var(--accent) !important; border-color: var(--accent) !important; color: #000 !important; }
.btn-cancel { width: 100%; }

/* ── Main content ──────────────────────────────────────── */
.main-content {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
}

/* Stats row */
.stats-row {
  display: flex;
  gap: 14px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}
.stat-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 16px 22px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 120px;
}
.stat-card.accent { border-color: var(--accent); }
.stat-card.add-new {
  border-color: var(--accent2);
  cursor: pointer;
  transition: background 0.2s;
}
.stat-card.add-new:hover { background: var(--surface2); }
.stat-num   { font-size: 28px; font-weight: 700; color: var(--accent); line-height: 1; }
.stat-label { font-size: 12px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; }

/* Loader / empty */
.loader-wrap  { padding: 20px; }
.empty-state  { text-align: center; padding: 60px 20px; color: var(--muted); }
.empty-state p { font-size: 18px; margin-bottom: 16px; }

/* ── Menu Grid ──────────────────────────────────────────── */
.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 18px;
}

.menu-card {
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: transform 0.2s, border-color 0.2s;
}
.menu-card:hover { transform: translateY(-3px); border-color: var(--accent); }

.card-img-wrap { height: 160px; overflow: hidden; background: var(--surface2);border-radius:8px }
.card-img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.3s; }
.menu-card:hover .card-img { transform: scale(1.04); }
.card-img-placeholder {
  width: 100%; height: 100%;
  display: flex; align-items: center; justify-content: center;
  font-size: 40px; color: var(--muted);
}


.card-name  { font-size: 15px; font-weight: 600; line-height: 1.3; }
.card-price { font-size: 14px; font-weight: 700; color: var(--accent); white-space: nowrap; }

.card-actions {
  display: flex;
  gap: 8px;
  padding: 5px 5px 5px;
}
.card-actions .el-button { flex: 1; font-size: 12px; }

/* ── Responsive ─────────────────────────────────────────── */
@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    top: 0; left: 0; bottom: 0;
    width: min(var(--sidebar-w), 88vw);
    z-index: 150;
    transform: translateX(-100%);
    border-right: 1px solid var(--border);
  }
  .sidebar.open { transform: translateX(0); }

  .close-btn { display: block; }

  .topbar { padding: 0 14px; }
  .brand-name { font-size: 16px; }
  .search-input { max-width: 160px; }
  .badge { display: none; }

  .main-content { padding: 16px; }
  .menu-grid { grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 12px; }

  .stats-row { gap: 10px; }
  .stat-card { padding: 12px 16px; min-width: 90px; }
  .stat-num { font-size: 22px; }
}

@media (min-width: 769px) {
  .hamburger { display: none; }
  .close-btn  { display: none !important; }
  .sidebar-overlay { display: none !important; }
  .sidebar { transform: none !important; position: relative; }
}
</style>