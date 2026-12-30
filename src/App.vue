<!-- 使用者可以從登入頁面登入，並轉到後台商品頁面
    使用者若尚未登入，畫面會切換回登入頁
    使用者可以查看產品列表
    使用者可以點擊單一產品，查看詳細資訊 -->

<script setup>
  import { ref, onMounted, useTemplateRef, computed} from 'vue'
  import axios from 'axios'; // 引入 axios
  import { Modal } from 'bootstrap';


  const baseUrl = import.meta.env.VITE_API_BASE;
  const apiPath = import.meta.env.VITE_API_PATH;

  const user = ref({
      username:'',
      password:''
  })
  // 切換頁面(產品or登入)
  const loginSuccess = ref(false);
  // 產品列表
  const products = ref([]);
  // 單一產品細節
  const tempProduct = ref(null);

  // 取得產品列表
  const getProducts = async () => {
    try{
      const response = await axios.get(`${baseUrl}/api/${apiPath}/admin/products`);
        products.value = response.data.products;
      
    }catch(error){
      alert(`取得產品列表失敗：${error.response?.data?.message}`);
    }
  }

  // 登入功能
  const login = async () =>{
    
    try{
      const res = await axios.post(`${baseUrl}/admin/signin`,user.value)

      // 解構賦值
      const { token, expired } = res.data; 

      // 寫進 cookie，然後設定到期時間與路徑
      document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;

      // 設定預設Header，透過axios發送的請求都會自動攜帶Token
      axios.defaults.headers.common.Authorization = token;

      // 登入後取得產品列表
      await getProducts();
      
      loginSuccess.value = true;
      // console.log(res);
    }catch(error){
      alert(`登入失敗：${error.response?.data?.message}`);
    }
    
  }

  // 檢查cookie裡的token：驗證通過就直接進產品畫面，沒有token或驗證失敗則留在登入畫面
  const checkLogin = async () => {

    const token = document.cookie
      // 把cookie字串拆成陣列，然後找到hexToken=開頭的項目，再拆成=兩邊，取第二個項目
      .split('; ')
      .find((row) => row.startsWith('hexToken='))
      // ?. 的意思是「前面有找到才繼續執行，如果沒找到就返回undefined」，這樣就不用擔心找不到hexToken=開頭的項目而報錯
      ?.split('=')[1];

    // 如果沒有token，則返回，不往下執行
    if (!token) return;
    
    // 設定預設Header，透過axios發送的請求都會自動攜帶Token
    axios.defaults.headers.common.Authorization = token;
    try {
      // 問 API token 有沒有效
      await axios.post(`${baseUrl}/api/user/check`);
      // 如果token有效，則取得產品列表，過期或無效，則跳到catch
      await getProducts();
      // 設定登入成功
      loginSuccess.value = true;
    } catch (error) {
        //驗證失敗，清除 cookie 與 axios header，避免下次還拿舊 token 驗證
      document.cookie =
        "hexToken=; path=/; expires=Thu, 01 Jan 1970 00:00:00 GMT;";
      delete axios.defaults.headers.common.Authorization;
      console.error(error.response?.data?.message);

    }
  };

  const modalBox = useTemplateRef('modalBox')
  let productModal = null;
// 現在是 new、edit 還是 delete
  const modalType = ref('');
  // modal裡在處理的產品
  const editProduct = ref({});

  // 新增產品時的資料欄位
  const emptyProduct = {
    title:'',
    category:'',
    unit:'',
    price:0,
    origin_price:0,
    description:'',
    content:'',
    is_enabled:0,
    imagesUrl:[],
    imageUrl:''
  }
  //避免資料重複儲存
  const isSubmitting = ref(false);

  //用computed，modal的標題會根據modalType自動換標題
  const modalTitle = computed(()=>{
    if(modalType.value === 'delete') return '刪除產品';
    if(modalType.value === 'edit') return '編輯產品';
    return '新增產品';
  });

  const openModal = (type,item) => {
   modalType.value = type;
   //淺拷貝，避免改到列表上的產品
   editProduct.value = {
    ...item,
    is_enabled:item.is_enabled ? 1 : 0,
    //有副圖就用，沒圖就空
    imagesUrl:[...(item.imagesUrl || [])],
   };
   //開modal
   productModal.show();
  };

  // 刪除產品，用id告訴後端要刪哪筆
  const deleteProduct = async () =>{
    try{
      await axios.delete(`${baseUrl}/api/${apiPath}/admin/product/${editProduct.value.id}`);
      productModal.hide();
      //成功後關modal，重新取得列表
      await getProducts();
    } catch(error){
      alert(`刪除失敗:${error.response?.data?.message}`);
    }
  };

  //儲存產品，新增和編輯都用
  const saveProduct = async()=>{
    //先拿掉空的副圖網址
    const data ={
      ...editProduct.value,
      imagesUrl:editProduct.value.imagesUrl.filter((url) => url.trim() !==''),
    };
    isSubmitting.value = true;
    //照 modalType 決定怎麼送資料
    try{
      if(modalType.value === 'new'){
        await axios.post(`${baseUrl}/api/${apiPath}/admin/product`, { data });
      } else{
        await axios.put(`${baseUrl}/api/${apiPath}/admin/product/${editProduct.value.id}`,{ data });
      }
      productModal.hide();
      await getProducts();
    } catch(error){
      alert(`儲存失敗QQ : ${error.response?.data?.message}`);
    } finally{
      //不管成功或失敗都會把按鈕解開
      isSubmitting.value = false;
    }
  };

  onMounted(() => {
    //寫在onMounted裡面，畫面出現才抓得到
    productModal = new Modal(modalBox.value,{ keyboard: false });

    // 檢查cookie裡的token：驗證通過就直接進產品畫面，沒有token或驗證失敗則留在登入畫面
    checkLogin();
  });

</script>



<template>

  <!-- 產品頁 -->
  <div v-if="loginSuccess" class="container py-5">
    <div class="row g-4">
      <!-- 左邊：產品列表 -->
      <div class="col-lg-7">
        <h2 class="h4 mb-3">產品列表</h2>
        <button type="button" class="btn btn-primary mb-3" v-on:click="openModal('new',emptyProduct)">新增產品</button>
        <div class="panel table-responsive">
          <table class="table align-middle mb-0">
            <thead>
              <tr>
                <th>產品名稱</th>
                <th class="text-end">原價</th>
                <th class="text-end">售價</th>
                <th class="text-center">是否啟用</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <template v-if="products && products.length > 0">
                <tr v-for="item in products" v-bind:key="item.id">
                  <td>{{ item.title }}</td>
                  <td class="text-end text-secondary">{{ item.origin_price }}</td>
                  <td class="text-end">{{ item.price }}</td>
                  <td class="text-center":class="item.is_enabled ? 'text-success' : 'text-danger'">{{ item.is_enabled ? '啟用' : '未啟用' }}</td>
                  <td class="text-end">
                    <button type="button" class="btn btn-sm btn-outline-primary text-nowrap me-1" v-on:click="tempProduct = item">查看細節</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary text-nowrap me-1" v-on:click="openModal('edit',item)">編輯</button>
                    <button type="button" class="btn btn-sm btn-outline-danger text-nowrap" v-on:click="openModal('delete',item)">刪除</button>
                  </td>
                </tr>
              </template>
              <tr v-else>
                <td colspan="5" class="text-center text-secondary py-5">尚無產品資料</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- 右邊：產品細節 -->
      <div class="col-lg-5">
        <h2 class="h4 mb-3">產品細節</h2>
        <div v-if="tempProduct" class="panel">
          <img v-bind:src="tempProduct.imageUrl" class="primary-image" alt="主圖" />
          <h3 class="h5 mt-3">
            {{ tempProduct.title }}
            <span class="badge bg-primary ms-2">{{ tempProduct.category }}</span>
          </h3>
          <p class="mb-3">
            <span class="fs-4 fw-bold">{{ tempProduct.price }} 元</span>
            <del class="text-secondary ms-2">{{ tempProduct.origin_price }} 元</del>
          </p>
          <p class="mb-1">商品描述：{{ tempProduct.description }}</p>
          <p class="mb-3">商品內容：{{ tempProduct.content }}</p>
          <div class="image-grid">
            <img
              v-for="url in tempProduct.imagesUrl"
              v-bind:key="url"
              v-bind:src="url"
              class="images"
              alt="副圖"
            />
          </div>
        </div>
        <p v-else class="panel text-center text-secondary py-5">請選擇一個商品查看</p>
      </div>
    </div>
  </div>

  <!-- 登入頁 -->
  <div v-else class="login-page">
    <div class="login-box panel">
      <h1 class="h3 mb-4 text-center">請先登入</h1>
      <form id="form" @submit.prevent="login">
        <div class="form-floating mb-3">
          <input type="email" v-model="user.username" class="form-control" id="username"
            placeholder="name@example.com" required autofocus>
          <label for="username">Email address</label>
        </div>
        <div class="form-floating mb-4">
          <input type="password" v-model="user.password" class="form-control" id="password"
            placeholder="Password" required>
          <label for="password">Password</label>
        </div>
        <button class="btn btn-lg btn-primary w-100" type="submit">登入</button>
      </form>
    </div>
    <p class="mt-4 mb-0 text-secondary">&copy; 2021~∞ - 六角學院</p>
  </div>

  <!-- 彈出視窗 -->
  <div class="modal fade" ref="modalBox" tabindex="-1">
    <div class="modal-dialog modal-xl">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">{{modalTitle}}</h5>
          <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
        </div>
        <!-- 用v-model讓input和editProduct同步，
        新增時用 emptyProduct 當空白資料，編輯時用該產品的資料。 -->
        <div class="modal-body">
          <p v-if="modalType === 'delete'"> 確定要刪除{{editProduct.title}}嗎?</p>
          <form v-else @submit.prevent>
            <div class="mb-3">
              <label for="title" class="form-label">產品名稱</label>
              <input id="title" type="text" class="form-control" v-model="editProduct.title">
            </div>
            <div class="mb-3">
              <label for="category" class="form-label">分類</label>
              <input id="category" type="text" class="form-control" v-model="editProduct.category">
            </div>
            <div class="mb-3">
              <label for="price" class="form-label">售價</label>
              <input id="price" type="number" min="0" class="form-control" v-model.number="editProduct.price">
            </div>
            <div class="mb-3">
              <label for="origin_price" class="form-label">原價</label>
              <input id="origin_price" type="number" min="0" class="form-control" v-model.number="editProduct.origin_price">
            </div>
            <div class="mb-3">
              <label for="unit" class="form-label">單位</label>
              <input id="unit" type="text" class="form-control" v-model="editProduct.unit">
            </div>
            <div class="mb-3">
              <label for="description" class="form-label">描述</label>
              <textarea id="description" class="form-control" v-model="editProduct.description"></textarea>
            </div>
            <div class="mb-3">
              <label for="content" class="form-label">內容</label>
              <textarea id="content" class="form-control" v-model="editProduct.content"></textarea>
            </div>
            <div class="mb-3">
              <label for="imageUrl" class="form-label">主圖網址</label>
              <input id="imageUrl" type="text" class="form-control" v-model="editProduct.imageUrl">
              <img v-if="editProduct.imageUrl" :src="editProduct.imageUrl" class="primary-image mt-2" alt="主圖預覽">
            </div>
            <div class="mb-3">
              <p class="mb-2">副圖網址</p>
              <div v-for="(url, index) in editProduct.imagesUrl" :key="index" class="mb-2">
                <input type="text" class="form-control" :aria-label="`副圖 ${index + 1}`" v-model="editProduct.imagesUrl[index]">
                <img v-if="url" :src="url" class="images mt-2" style="width: 120px" alt="副圖預覽">
              </div>
              
              <button type="button" class="btn btn-sm btn-outline-primary me-2" @click="editProduct.imagesUrl.push('')">新增副圖</button>
              <button type="button" class="btn btn-sm btn-outline-danger me-2" @click="editProduct.imagesUrl.pop()">刪除最後一張</button>
            </div>
            <div class="form-check">
              <input id="is_enabled" type="checkbox" class="form-check-input"
                v-model="editProduct.is_enabled" :true-value="1" :false-value="0">
              <label for="is_enabled" class="form-check-label">是否啟用</label>
            </div>  
          </form>
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">取消</button>
          <!-- 只有在刪除模式時，才跑出確認刪除按鈕 -->
          <button v-if="modalType === 'delete'" type="button" class="btn btn-danger" v-on:click="deleteProduct">確認刪除</button>
          <button v-else type="button" class="btn btn-primary" :disabled="isSubmitting"v-on:click="saveProduct">
            {{ isSubmitting? '儲存中...':'儲存' }}
          </button>
        </div>
      </div>
    </div>
  </div>

</template>

<style scoped>

</style>