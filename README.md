let timerInterval;
let mandatoryInterval; 
let negotiationTime = 24 * 3600; 
let mandatoryTime = 15 * 60; 
let negotiationBypassed = false; 
let isChatActiveSession = false; 
let simulatedHour = 9; 
let isBusinessHour = true; 
let exitingChatUser = '';
let currentPreImage = null; 

// --- FORCE HIDE POPUPS ---
function forceHideAllPopups() {
    let popups = ['confirm-modal', 'promotion-modal', 'strict-modal', 'cust-exit-modal', 'shop-exit-modal', 'shop-form', 'shop-form-mandatory', 'cust-waiting-mandatory', 'shop-attachment-modal', 'cust-toast', 'shop-toast', 'cust-popup'];
    popups.forEach(id => {
        let el = document.getElementById(id);
        if(el) el.classList.add('hidden');
    });
}

function setSimulationTime() {
    let input = document.getElementById('sim-hour').value;
    simulatedHour = parseInt(input);
    document.getElementById('sim-status').innerText = `Đang dùng: ${simulatedHour < 10 ? '0'+simulatedHour : simulatedHour}:00`;
    updateStatusBar();
    resetDemo(); 
    isBusinessHour = checkBusinessHours(); 
}

function updateStatusBar() {
  let displayTime = `${simulatedHour < 10 ? '0'+simulatedHour : simulatedHour}:00`;
  document.getElementById('clock-cust').innerText = displayTime;
  document.getElementById('clock-shop').innerText = displayTime;
}
updateStatusBar();

function checkBusinessHours() {
    if (simulatedHour >= 8 && simulatedHour < 19) return true;
    return false;
}

// --- CUSTOMER FLOW ---
function handleReturnRequest() {
  if (isChatActiveSession) {
      reEnterChat('cust');
      return;
  }
  if (negotiationBypassed) {
     goToDisputeDirectly();
  } else {
     showConfirmPopup();
  }
}

function goToDisputeDirectly() {
     document.getElementById('cust-step-1').classList.add('hidden');
     document.getElementById('dispute-form').classList.remove('hidden');
     document.getElementById('cust-header-1').classList.add('hidden');
     document.getElementById('cust-header-3').classList.remove('hidden');
     
     document.getElementById('shop-step-1').classList.add('hidden');
     document.getElementById('shop-dispute-view').classList.remove('hidden');
     document.getElementById('shop-status-text').innerText = "Khách đang điền thông tin khiếu nại...";
}

function showConfirmPopup() {
  forceHideAllPopups(); 
  document.getElementById('confirm-modal').classList.remove('hidden');
}

function closeConfirmPopup() {
  document.getElementById('confirm-modal').classList.add('hidden');
}

function showPromotionPopup() {
    document.getElementById('confirm-modal').classList.add('hidden');
    document.getElementById('promotion-modal').classList.remove('hidden');
}

function changeMindToChat() {
    document.getElementById('promotion-modal').classList.add('hidden');
    showConfirmPopup(); 
}

function confirmStandardReturn() {
    document.getElementById('promotion-modal').classList.add('hidden');
    negotiationBypassed = true; 
    goToDisputeDirectly();
}

function showStrictWarning() {
    document.getElementById('confirm-modal').classList.add('hidden');
    document.getElementById('strict-modal').classList.remove('hidden');
}

function backToConfirm() {
    document.getElementById('strict-modal').classList.add('hidden');
    showConfirmPopup();
}

// --- WAITING ROOM ---
function startWaitingProcess() {
    forceHideAllPopups();
    document.getElementById('cust-step-1').classList.add('hidden');
    document.getElementById('cust-waiting-room').classList.remove('hidden');
    document.getElementById('cust-header-1').classList.add('hidden');
    document.getElementById('cust-header-wait').classList.remove('hidden');
    document.getElementById('shop-step-1').classList.remove('hidden'); 
    
    isChatActiveSession = true;
    isBusinessHour = checkBusinessHours();
    if (isBusinessHour) {
        document.getElementById('cust-timer-label').innerText = "ĐANG CHỜ SHOP...";
        document.getElementById('out-of-hours-msg').classList.add('hidden');
        startTimer();
    } else {
        document.getElementById('cust-timer-label').innerText = "ĐANG CHỜ GIỜ MỞ CỬA...";
        document.getElementById('waiting-timer').innerText = "Pending";
        document.getElementById('out-of-hours-msg').classList.remove('hidden');
        let nextStartDay = (simulatedHour >= 19) ? "sáng mai" : "sáng nay";
        document.getElementById('out-of-hours-text').innerHTML = 
            `⏰ <strong>Giờ làm việc:</strong> 08:00 - 19:00<br>` +
            `🌙 Shop đã nghỉ. Thời gian 24h sẽ tính từ <strong>08:00 ${nextStartDay}</strong>.`;
    }
}

function triggerPreUpload() { document.getElementById('pre-file-input').click(); }

function handlePreFile(input) {
    if (input.files && input.files[0]) {
        var reader = new FileReader();
        reader.onload = function (e) {
            currentPreImage = e.target.result; 
            let box = document.getElementById('pre-upload-box');
            box.innerHTML = `<img src="${currentPreImage}" style="width:100%; height:100%; object-fit:cover">`;
            box.style.border = "2px solid #26aa99";
        }
        reader.readAsDataURL(input.files[0]);
    }
}

// Logic cho Input "Khác"
function toggleOtherInput(type) {
    let selectId = type === 'pre' ? 'cust-pre-chat-select' : 'dispute-reason-select';
    let inputId = 'cust-pre-chat-other'; 
    
    let select = document.getElementById(selectId);
    let input = document.getElementById(inputId);
    
    if (select && input) {
        if (select.value === "other") {
            input.classList.remove('hidden');
        } else {
            input.classList.add('hidden');
        }
    }
}

function cancelWaiting() {
    forceHideAllPopups();
    document.getElementById('cust-waiting-room').classList.add('hidden');
    document.getElementById('cust-header-wait').classList.add('hidden');
    document.getElementById('cust-step-1').classList.remove('hidden');
    document.getElementById('cust-header-1').classList.remove('hidden');
    
    isChatActiveSession = false;
    document.getElementById('cust-pre-chat-select').value = "";
    document.getElementById('cust-pre-chat-other').value = "";
    document.getElementById('cust-pre-chat-other').classList.add('hidden');
    
    document.getElementById('btn-send-pre').disabled = false;
    document.getElementById('btn-send-pre').style.opacity = 1;
    document.getElementById('waiting-status').innerText = "";
    
    let box = document.getElementById('pre-upload-box');
    box.innerHTML = "📷";
    box.style.border = "1px dashed #aaa";
    currentPreImage = null;
    
    document.getElementById('task-card-template').classList.add('hidden');
    document.getElementById('no-task-msg').classList.remove('hidden');
    document.getElementById('task-count').innerText = "0";
    
    clearInterval(timerInterval);
    timerInterval = null;
    negotiationTime = 24 * 3600;
}

function sendPreChatMessage() {
    let select = document.getElementById('cust-pre-chat-select');
    let reason = select.value;
    let reasonText = select.options[select.selectedIndex].text;
    
    if(reason === "other") {
        reasonText = document.getElementById('cust-pre-chat-other').value;
        if(reasonText.trim() === "") { alert("Vui lòng nhập lý do."); return; }
    }
    
    if(reason === "") {
        alert("Vui lòng chọn lý do."); return;
    }
    
    document.getElementById('waiting-status').innerText = "Đã gửi. Đang chờ Shop phản hồi...";
    document.getElementById('btn-send-pre').disabled = true;
    document.getElementById('btn-send-pre').style.opacity = 0.5;
    createShopTask(reason, reasonText);
}

// --- SHOP TASK & TABS ---
let currentTab = 'all';

function switchTab(tabName) {
    currentTab = tabName;
    let tabs = document.querySelectorAll('.tab-btn');
    tabs.forEach(t => t.classList.remove('active'));
    
    // Highlight tab
    let clickedTab = Array.from(tabs).find(t => t.getAttribute('onclick').includes(tabName));
    if(clickedTab) clickedTab.classList.add('active');
    
    let taskCard = document.getElementById('task-card-template');
    let taskCategory = taskCard.getAttribute('data-category');
    
    // Logic lọc: Hiện nếu là 'all' HOẶC nếu category khớp
    if (currentTab === 'all' || currentTab === taskCategory) {
         if (document.getElementById('task-count').innerText !== "0") {
            taskCard.classList.remove('hidden');
            document.getElementById('no-task-msg').classList.add('hidden');
         }
    } else {
        taskCard.classList.add('hidden');
        if (document.getElementById('task-count').innerText !== "0") {
            document.getElementById('no-task-msg').classList.remove('hidden'); 
        }
    }
}

function createShopTask(category, displayReason) {
    document.getElementById('no-task-msg').classList.add('hidden');
    let taskCard = document.getElementById('task-card-template');
    taskCard.classList.remove('hidden');
    
    // Mapping category từ value của select
    // 'faulty' -> 'faulty', 'shattered' -> 'shattered', etc.
    taskCard.setAttribute('data-category', category);
    
    document.getElementById('task-reason').innerText = displayReason;
    document.getElementById('task-count').innerText = "1";
    
    if(currentPreImage) {
        document.getElementById('shop-task-attachment').classList.remove('hidden');
    } else {
        document.getElementById('shop-task-attachment').classList.add('hidden');
    }
    
    if(isBusinessHour) {
        document.getElementById('task-status-label').innerText = "🟢 Đang đếm ngược (Trong giờ)";
        document.getElementById('task-status-label').style.color = "#27ae60";
        taskCard.classList.remove('locked-task');
        taskCard.onclick = shopOpenTask; 
        startTimer(); 
    } else {
        document.getElementById('task-status-label').innerText = "🔒 Đang khóa (Ngoài giờ làm việc)";
        document.getElementById('task-status-label').style.color = "#999";
        document.getElementById('task-timer-display').innerText = "Pending";
        taskCard.classList.add('locked-task');
        taskCard.onclick = null; 
        clearInterval(timerInterval);
        timerInterval = null;
    }
    
    // Refresh filter
    switchTab(currentTab);
}

function viewShopAttachment() {
    if(currentPreImage) {
        document.getElementById('shop-view-img-container').innerHTML = `<img src="${currentPreImage}" style="max-width:100%">`;
        document.getElementById('shop-attachment-modal').classList.remove('hidden');
    }
}

function shopOpenTask() {
    if(document.getElementById('task-card-template').classList.contains('locked-task')) return;

    forceHideAllPopups(); 
    
    document.getElementById('shop-step-1').classList.add('hidden');
    document.getElementById('shop-step-2').classList.remove('hidden');
    
    document.getElementById('shop-header').innerHTML = `
       <span id="shop-exit-btn" class="close-header-btn" style="position:absolute; right:15px;" onclick="confirmExitChat('shop')">×</span>
       <span>Thương lượng 24h</span>
    `;
    
    if(!document.getElementById('cust-waiting-room').classList.contains('hidden')) {
        document.getElementById('cust-waiting-room').classList.add('hidden');
        document.getElementById('cust-header-wait').classList.add('hidden');
        document.getElementById('cust-step-2').classList.remove('hidden');
        document.getElementById('cust-header-2').classList.remove('hidden');
        
        if(currentPreImage) appendMessage('cust', currentPreImage, 'image');
        let reason = document.getElementById('task-reason').innerText;
        if(reason) appendMessage('cust', "Lý do: " + reason, 'text');
    }
}

// --- EXIT CHAT ---
function confirmExitChat(user) {
    exitingChatUser = user;
    if(user === 'cust') {
        document.getElementById('cust-exit-modal').classList.remove('hidden');
    } else {
        document.getElementById('shop-exit-modal').classList.remove('hidden');
    }
}

function stayInChat(user) {
    if(user === 'cust') {
        document.getElementById('cust-exit-modal').classList.add('hidden');
    } else {
        document.getElementById('shop-exit-modal').classList.add('hidden');
    }
}

function exitChatReal(user) {
    if(user === 'cust') {
        document.getElementById('cust-exit-modal').classList.add('hidden');
        document.getElementById('cust-step-2').classList.add('hidden');
        document.getElementById('cust-header-2').classList.add('hidden');
        document.getElementById('cust-step-1').classList.remove('hidden');
        document.getElementById('cust-header-1').classList.remove('hidden');
        
        document.getElementById('btn-main-cust').innerText = "💬 Vào lại khung chat";
        document.getElementById('btn-main-cust').classList.remove('btn-red');
        document.getElementById('btn-main-cust').classList.add('btn-green');
    } else {
        document.getElementById('shop-exit-modal').classList.add('hidden');
        document.getElementById('shop-step-2').classList.add('hidden');
        document.getElementById('shop-step-1').classList.remove('hidden');
        document.getElementById('shop-header').innerHTML = "Kênh Người Bán";
    }
}

function reEnterChat(user) {
    if(user === 'cust') {
        document.getElementById('cust-step-1').classList.add('hidden');
        document.getElementById('cust-header-1').classList.add('hidden');
        document.getElementById('cust-step-2').classList.remove('hidden');
        document.getElementById('cust-header-2').classList.remove('hidden');
    }
}

function showToast(targetUser, text) {
    let isHidden = false;
    if(targetUser === 'cust' && document.getElementById('cust-step-2').classList.contains('hidden')) isHidden = true;
    if(targetUser === 'shop' && document.getElementById('shop-step-2').classList.contains('hidden')) isHidden = true;

    if(isHidden) {
        let toastId = targetUser === 'cust' ? 'cust-toast' : 'shop-toast';
        let bodyId = targetUser === 'cust' ? 'cust-toast-body' : 'shop-toast-body';
        let toast = document.getElementById(toastId);
        document.getElementById(bodyId).innerText = text;
        toast.classList.remove('hidden');
        setTimeout(() => { toast.classList.add('hidden'); }, 3000); 
    }
}

function toastClick(user) {
    document.getElementById(user + '-toast').classList.add('hidden');
    if(user === 'cust') reEnterChat('cust');
    else shopOpenTask();
}

function startTimer() {
  if(!timerInterval) {
      timerInterval = setInterval(() => {
        if(negotiationTime > 0) {
          negotiationTime--;
          updateAllTimers(negotiationTime);
        } else {
          clearInterval(timerInterval);
          triggerMandatoryPhase();
        }
      }, 1000); 
  }
}

function updateAllTimers(time) {
  let h = Math.floor(time / 3600);
  let m = Math.floor((time % 3600) / 60);
  let s = time % 60;
  let str = `${h < 10 ? '0'+h : h}:${m < 10 ? '0'+m : m}:${s < 10 ? '0'+s : s}`;
  if(document.getElementById('timer-display')) document.getElementById('timer-display').innerText = str;
  if(document.getElementById('shop-timer-display')) document.getElementById('shop-timer-display').innerText = str;
  if(document.getElementById('waiting-timer')) document.getElementById('waiting-timer').innerText = str;
  if(document.getElementById('task-timer-display')) document.getElementById('task-timer-display').innerText = str;
}

function simulateTimeout() {
  negotiationTime = 3; 
}

function triggerMandatoryPhase() {
  if(!document.getElementById('cust-waiting-room').classList.contains('hidden')) {
      customerDecideToDispute(); 
      return;
  }

  document.getElementById('shop-form-mandatory').classList.remove('hidden');
  document.getElementById('cust-waiting-mandatory').classList.remove('hidden');
  
  mandatoryInterval = setInterval(() => {
        if(mandatoryTime > 0) {
            mandatoryTime--;
            let mm = Math.floor(mandatoryTime / 60);
            let ss = mandatoryTime % 60;
            document.getElementById('mandatory-countdown').innerText = 
                `${mm < 10 ? '0'+mm : mm}:${ss < 10 ? '0'+ss : ss}`;
        } else {
            clearInterval(mandatoryInterval);
             document.getElementById('shop-select-mandatory').value = 4;
             sendMandatory();
        }
    }, 1000);
}

function customerDecideToDispute() {
    goToDisputeDirectly();
}

function checkEnter(event, role) {
  if (event.key === "Enter") sendMessage(role);
}
function sendMessage(sender) {
  let inputId = sender === 'cust' ? 'cust-input' : 'shop-input';
  let msgText = document.getElementById(inputId).value;
  if (msgText.trim() === "") return;
  document.getElementById(inputId).value = "";
  appendMessage(sender, msgText, 'text');
  let target = sender === 'cust' ? 'shop' : 'cust';
  showToast(target, msgText);
}

function triggerChatUpload() { document.getElementById('chat-file-input').click(); }
function handleChatFile(input, sender) {
    if (input.files && input.files[0]) {
        var reader = new FileReader();
        reader.onload = function (e) { appendMessage(sender, e.target.result, 'image'); }
        reader.readAsDataURL(input.files[0]);
    }
}
function sendChatImage(sender) {
    if(sender === 'shop') {
        appendMessage(sender, "https://cdn-icons-png.flaticon.com/512/3074/3074767.png", 'image');
        showToast('cust', '[Hình ảnh]');
    }
}
function appendMessage(sender, content, type) {
  let custHistory = document.getElementById('cust-chat-history');
  let shopHistory = document.getElementById('shop-chat-history');
  let custDiv = document.createElement('div');
  custDiv.classList.add('msg', sender === 'cust' ? 'me' : 'other');
  if(type === 'image') custDiv.innerHTML = `<img src="${content}" class="chat-image">`;
  else custDiv.innerText = content;
  let shopDiv = document.createElement('div');
  shopDiv.classList.add('msg', sender === 'shop' ? 'me' : 'other');
  if(type === 'image') shopDiv.innerHTML = `<img src="${content}" class="chat-image">`;
  else shopDiv.innerText = content;
  custHistory.appendChild(custDiv);
  shopHistory.appendChild(shopDiv);
  custHistory.scrollTop = custHistory.scrollHeight;
  shopHistory.scrollTop = shopHistory.scrollHeight;
}

function showMakerForm() { document.getElementById('shop-form').classList.remove('hidden'); }
function closeMakerForm() { document.getElementById('shop-form').classList.add('hidden'); }

function sendProposal() {
  let val = document.getElementById('shop-select').value;
  closeMakerForm();
  showCustomerPopup(val);
}

function showCustomerPopup(val) {
  let text = "";
  let showWarning = false;
  if(val == 1) { text = "Shop đề nghị bạn HỦY YÊU CẦU và Giữ hàng."; showWarning = true; } 
  else if (val == 2) { text = "Shop đồng ý HOÀN TIỀN NGAY 100%. Bạn không cần trả hàng."; } 
  else if (val == 3) { text = "Shop đồng ý: TRẢ HÀNG & HOÀN TIỀN. Mã vận đơn sẽ cấp ngay."; }
  document.getElementById('proposal-text').innerText = text;
  if(showWarning) document.getElementById('warning-text').classList.remove('hidden');
  else document.getElementById('warning-text').classList.add('hidden');
  document.getElementById('cust-popup').classList.remove('hidden');
}

function sendMandatory() {
  let val = document.getElementById('shop-select-mandatory').value;
  document.getElementById('shop-form-mandatory').classList.add('hidden');
  document.getElementById('cust-waiting-mandatory').classList.add('hidden');
  clearInterval(mandatoryInterval); 
  if(val == 4) customerReject();
  else showCustomerPopup(val);
}

function customerAgree() {
  document.getElementById('cust-popup').classList.add('hidden');
  clearInterval(timerInterval);
  showFinalResult("success", "THÀNH CÔNG ✅", "Đồng thuận đã được ghi nhận. Hệ thống đang xử lý.");
}

function customerReject() {
  document.getElementById('cust-popup').classList.add('hidden');
  clearInterval(timerInterval);
  hideAllScreens();
  document.getElementById('cust-reject-step').classList.remove('hidden');
  document.getElementById('shop-dispute-view').classList.remove('hidden');
}

function goToDispute() {
  hideAllScreens();
  document.getElementById('dispute-form').classList.remove('hidden');
  document.getElementById('cust-header-3').classList.remove('hidden');
  document.getElementById('shop-dispute-view').classList.remove('hidden');
  negotiationBypassed = true; 
  isChatActiveSession = false;
}

function triggerUpload(type) { document.getElementById('file-upload-' + type).click(); }
function previewFile(type) {
  let box = document.getElementById('box-' + type);
  if(type === 'photo') box.innerHTML = "<img src='https://cdn-icons-png.flaticon.com/512/3342/3342137.png'>"; 
  else box.innerHTML = "<img src='https://cdn-icons-png.flaticon.com/512/3074/3074767.png'>"; 
  box.style.border = "2px solid #26aa99"; 
}

function submitDispute() {
  hideAllScreens();
  let resDiv = document.getElementById('final-screen');
  resDiv.classList.remove('hidden');
  document.getElementById('final-icon').innerText = "📩";
  document.getElementById('final-result-text').innerText = "ĐÃ GỬI YÊU CẦU";
  document.getElementById('final-result-desc').innerText = "Shopee đã ghi nhận bằng chứng. Kết quả sẽ có trong 3-5 ngày.";
  
  document.getElementById('shop-dispute-view').classList.remove('hidden');
  updateShopTracker();
}

function updateShopTracker() {
  document.getElementById('line-1').classList.remove('inactive-line');
  let step2Icon = document.querySelector('#track-step-2 .icon-circle');
  step2Icon.classList.remove('inactive');
  document.getElementById('shop-status-text').innerText = "Khách đã gửi bằng chứng. Vui lòng phản hồi trong 2 ngày.";
  document.getElementById('shop-status-text').style.color = "#ee4d2d";
  document.getElementById('shop-status-text').style.fontWeight = "bold";
}

function showFinalResult(type, title, desc) {
  hideAllScreens();
  let resDiv = document.getElementById('final-screen');
  resDiv.classList.remove('hidden');
  let iconDiv = document.getElementById('final-icon');
  if (type === 'success') {
    iconDiv.innerText = "🎉";
    document.getElementById('shop-final-screen').classList.remove('hidden');
  } else { iconDiv.innerText = "📩"; }
  document.getElementById('final-result-text').innerText = title;
  document.getElementById('final-result-desc').innerText = desc;
}

function hideAllScreens() {
   let screens = ['cust-step-1', 'cust-waiting-room', 'cust-step-2', 'cust-reject-step', 'dispute-form', 'final-screen', 
                  'shop-step-1', 'shop-step-2', 'shop-dispute-view', 'shop-final-screen'];
   screens.forEach(id => document.getElementById(id).classList.add('hidden'));
   
   let headers = ['cust-header-1', 'cust-header-2', 'cust-header-3', 'cust-header-wait'];
   headers.forEach(id => document.getElementById(id).classList.add('hidden'));
}

function resetDemo() {
  clearInterval(timerInterval);
  clearInterval(mandatoryInterval);
  timerInterval = null; 
  negotiationTime = 24 * 3600;
  mandatoryTime = 15 * 60;
  negotiationBypassed = false; 
  isChatActiveSession = false;
  hasUploadedPreImage = false;
  currentPreImage = null;
  
  forceHideAllPopups();
  hideAllScreens();
  
  document.getElementById('cust-step-1').classList.remove('hidden');
  document.getElementById('cust-header-1').classList.remove('hidden');
  document.getElementById('shop-step-1').classList.remove('hidden');
  
  document.getElementById('btn-main-cust').innerText = "Yêu cầu Trả hàng/Hoàn tiền";
  document.getElementById('btn-main-cust').classList.add('btn-red');
  document.getElementById('btn-main-cust').classList.remove('btn-green');
  
  document.getElementById('shop-header').innerHTML = "Kênh Người Bán";
  document.getElementById('task-card-template').classList.add('hidden');
  document.getElementById('no-task-msg').classList.remove('hidden');
  document.getElementById('task-count').innerText = "0";
  
  // Reset Tabs
  currentTab = 'all';
  let tabs = document.querySelectorAll('.tab-btn');
  tabs.forEach(t => t.classList.remove('active'));
  tabs[0].classList.add('active');

  let step2Icon = document.querySelector('#track-step-2 .icon-circle');
  if(step2Icon) step2Icon.classList.add('inactive');
  if(document.getElementById('line-1')) document.getElementById('line-1').classList.add('inactive-line');
  if(document.getElementById('shop-status-text')) {
      document.getElementById('shop-status-text').innerText = "Khách đang điền thông tin khiếu nại...";
      document.getElementById('shop-status-text').style.color = "black";
      document.getElementById('shop-status-text').style.fontWeight = "normal";
  }
  
  if(document.getElementById('box-photo')) {
      document.getElementById('box-photo').innerHTML = "<span style='font-size:20px'>📷</span><br>Thêm ảnh";
      document.getElementById('box-photo').style.border = "1px dashed #ee4d2d";
      document.getElementById('box-video').innerHTML = "<span style='font-size:20px'>🎥</span><br>Thêm video";
      document.getElementById('box-video').style.border = "1px dashed #ee4d2d";
  }
  
  if(document.getElementById('pre-upload-box')) {
      document.getElementById('pre-upload-box').innerHTML = "📷";
      document.getElementById('pre-upload-box').style.border = "1px dashed #aaa";
  }

  document.getElementById('cust-chat-history').innerHTML = '<div class="msg other"><strong>Hệ thống:</strong> Kết nối thành công. Bắt đầu 24h.</div>';
  document.getElementById('shop-chat-history').innerHTML = '<div class="msg other"><strong>Hệ thống:</strong> Đã kết nối với Khách.</div>';
  
  updateAllTimers(24*3600);
  document.getElementById('cust-input').value = "";
  document.getElementById('shop-input').value = "";
  document.getElementById('cust-pre-chat-select').value = "";
  document.getElementById('cust-pre-chat-other').value = "";
  document.getElementById('cust-pre-chat-other').classList.add('hidden');
  document.getElementById('btn-send-pre').disabled = false;
  document.getElementById('btn-send-pre').style.opacity = 1;
  document.getElementById('waiting-status').innerText = "";
  document.getElementById('out-of-hours-msg').classList.add('hidden');
}
