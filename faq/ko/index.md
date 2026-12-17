---
layout: default
title: 자주 묻는 질문
lang: ko
---
<style>
  .page-title { font-size: 24px; font-weight: 700; margin-bottom: 20px; }
  .toc { background: #fafafa; border: 1px solid #e8e8e8; border-radius: 10px; padding: 20px 24px; margin-bottom: 32px; }
  .toc-title { font-size: 14px; font-weight: 700; margin-bottom: 10px; color: #666; }
  .toc ul { list-style: none; padding-left: 0; margin: 0; }
  .toc li { font-size: 14px; margin-bottom: 4px; }
  .toc a { color: #EE8514; text-decoration: none; }
  .toc a:hover { text-decoration: underline; }
  .toc > ul > li { margin-bottom: 2px; }
  .toc details > summary {
    font-size: 14px; font-weight: 600; color: #EE8514; cursor: pointer;
    list-style: none; padding: 5px 0; display: flex; align-items: flex-start; gap: 7px;
  }
  .toc details > summary::-webkit-details-marker { display: none; }
  .toc details > summary::before {
    content: "\25B6"; font-size: 9px; line-height: 2.1; color: #EE8514;
    flex: 0 0 auto; transition: transform .15s ease;
  }
  .toc details[open] > summary::before { transform: rotate(90deg); }
  .toc details > summary:hover { text-decoration: underline; }
  .toc details > ul { padding-left: 20px; margin: 2px 0 10px; }
  .toc details > ul > li { font-size: 13.5px; margin-bottom: 7px; line-height: 1.55; }
  .toc details a { color: #555; }
  .toc details a:hover { color: #EE8514; }
  .faq-body h2, .faq-body h3 { scroll-margin-top: 16px; }
  .faq-body h2 { font-size: 18px; font-weight: 700; margin: 32px 0 12px; padding-bottom: 8px; border-bottom: 2px solid #f0f0f0; }
  .faq-body h3 { font-size: 16px; font-weight: 700; margin: 20px 0 6px; color: #EE8514; }
  .faq-body h3::before { content: "Q. "; }
  .faq-body h3 + p::before { content: "A. "; font-weight: bold; }
  .faq-body p { font-size: 15px; margin-bottom: 12px; }
  .faq-body ul, .faq-body ol { padding-left: 24px; margin-bottom: 12px; font-size: 15px; }
  .faq-body li { margin-bottom: 4px; }
  .faq-body a { color: #EE8514; }
  .faq-body blockquote { background: #f5f5f5; border-left: 4px solid #EE8514; padding: 12px 16px; border-radius: 4px; margin-bottom: 12px; font-size: 14px; }
  .faq-body table { border-collapse: collapse; width: 100%; margin-bottom: 16px; font-size: 14px; }
  .faq-body th, .faq-body td { border: 1px solid #eee; padding: 8px 12px; }
  .faq-body th { background: #f9f9f9; }
  @media (max-width: 600px) {
    .page-title { font-size: 20px; }
    .toc { padding: 16px 18px; }
    .toc details > summary { font-size: 13.5px; }
    .toc details > ul > li { font-size: 13px; }
    .faq-body h2 { font-size: 16px; }
    .faq-body h3 { font-size: 15px; }
    .faq-body p, .faq-body ul, .faq-body ol { font-size: 14px; }
    .faq-body table { display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
  }
</style>

<div class="page-title">자주 묻는 질문</div>
{% include lang-tabs.html section="faq" lang="ko" %}

<div class="toc">
  <div class="toc-title">📖 목차</div>
  <ul>
    <li>
      <details>
        <summary>🐾 시작하기</summary>
        <ul>
          <li><a href="#q-how-to-start">어떻게 시작하나요?</a></li>
          <li><a href="#q-change-profile">이름, 성별, 동물 이름은 나중에 변경할 수 있나요?</a></li>
          <li><a href="#q-no-notifications">알림이 오지 않습니다. 어떻게 해야 하나요?</a></li>
          <li><a href="#q-no-questions">질문이 오지 않습니다. 어떻게 해야 하나요?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📝 일문일답·커플 진단·답변</summary>
        <ul>
          <li><a href="#q-see-results">답변 결과는 어떻게 확인하나요?</a></li>
          <li><a href="#q-edit-answer">실수로 답변했습니다. 다시 할 수 있나요?</a></li>
          <li><a href="#q-quiz-draft">커플 진단 답변을 중간에 저장할 수 있나요?</a></li>
          <li><a href="#q-quiz-point-exchange">리아모 포인트를 커플 진단 티켓으로 교환할 수 있나요?</a></li>
          <li><a href="#q-comment-notification">답변에 댓글을 달면 상대방에게 알림이 가나요?</a></li>
          <li><a href="#q-partner-only-question">파트너에게는 최신 질문이 왔는데 저한테는 오지 않습니다.</a></li>
          <li><a href="#q-past-answers-missing">과거의 답변과 결과가 표시되지 않습니다.</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📷 앨범(매월의 추억)</summary>
        <ul>
          <li><a href="#q-memory-when">추억 등록은 언제부터 가능한가요?</a></li>
          <li><a href="#q-memory-edit">한 번 등록한 추억을 수정할 수 있나요?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📰 두 사람의 소식지</summary>
        <ul>
          <li><a href="#q-monthly-letter-not-received">「두 사람의 소식지」가 도착하지 않았어요. 왜 그런가요?</a></li>
          <li><a href="#q-monthly-letter-suspended">「두 사람의 소식지」가 계속 휴간이에요. 왜 그런가요?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🛠 설정 및 기능</summary>
        <ul>
          <li><a href="#q-delivery-time">질문이 오는 시간을 변경할 수 있나요?</a></li>
          <li><a href="#q-logout">로그아웃은 어떻게 하나요?</a></li>
          <li><a href="#q-transfer-data">기기 변경 시 데이터는 어떻게 인계하나요?</a></li>
          <li><a href="#q-link-sign-in">Apple과 Google 어느 쪽으로도 같은 계정에 로그인할 수 있나요?</a></li>
          <li><a href="#q-unlink-sign-in">추가(연동)한 로그인 방법을 해제할 수 있나요?</a></li>
          <li><a href="#q-link-used-by-another">「다른 Riamo 계정에서 사용 중이라 추가할 수 없어요」라고 표시됩니다.</a></li>
          <li><a href="#q-fresh-start-screen">로그인했더니 새로 시작하는 화면이 나옵니다.</a></li>
          <li><a href="#q-cohabitation">동거 여부는 변경할 수 있나요？</a></li>
          <li><a href="#q-future-anniversary">기념일에 미래 날짜를 설정할 수 있나요?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📅 기념일</summary>
        <ul>
          <li><a href="#q-fixed-anniversary">삭제하거나 이름을 변경할 수 없는 기념일이 있습니다. 왜인가요?</a></li>
          <li><a href="#q-anniversary-order">기념일의 순서를 변경하고 싶습니다.</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>💌 메시지 카드</summary>
        <ul>
          <li><a href="#q-card-edit">보낸 메시지 카드를 삭제하거나 편집할 수 있나요?</a></li>
          <li><a href="#q-card-timezone">파트너와 멀리 떨어져 살고 있습니다. 메시지 카드의 배달 시간은 어느 시간대를 기준으로 설정되나요?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🚪 탈퇴 및 페어 해제</summary>
        <ul>
          <li><a href="#q-delete-account">탈퇴 또는 계정 삭제는 어떻게 하나요?</a></li>
          <li><a href="#q-unpair">페어를 해제하려면 어떻게 하나요?</a></li>
          <li><a href="#q-partner-deleted">파트너가 계정을 삭제하면 어떻게 되나요?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>💳 구독</summary>
        <ul>
          <li><a href="#q-sub-features">구독으로 어떤 기능을 사용할 수 있나요?</a></li>
          <li><a href="#q-sub-both">두 사람 모두 구독해야 하나요?</a></li>
          <li><a href="#q-sub-contract">구독 중인 플랜이나 다음 갱신일은 어디에서 확인할 수 있나요?</a></li>
          <li><a href="#q-sub-cancel">구독을 해지하려면 어떻게 하나요?</a></li>
          <li><a href="#q-sub-cancel-timing">해지하면 바로 유료 기능을 사용할 수 없게 되나요?</a></li>
          <li><a href="#q-sub-after-cancel">이용 중이던 유료 기능（커플 진단 답변 결과나 추가한 하고 싶은 것 카테고리 등）은 해지 후 열람할 수 없나요?</a></li>
          <li><a href="#q-sub-device-change">구독 계약 중에 기기를 변경한 경우, 계약은 이어지나요?</a></li>
          <li><a href="#q-sub-not-working">구독 중인데 유료 기능이 작동하지 않습니다.</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🎟 친구 추천 쿠폰</summary>
        <ul>
          <li><a href="#q-referral-where">친구 추천 쿠폰은 어디에서 입력할 수 있나요?</a></li>
          <li><a href="#q-referral-not-received">쿠폰을 입력했는데 티켓을 받지 못했습니다.</a></li>
          <li><a href="#q-referral-limit">친구를 추천하면 몇 번이든 티켓을 받을 수 있나요?</a></li>
          <li><a href="#q-referral-own-code">우리 커플의 쿠폰 코드는 어디에서 확인할 수 있나요?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🏠 방·숍·리아모 포인트</summary>
        <ul>
          <li><a href="#q-point-earn">리아모 포인트는 어떻게 모을 수 있나요?</a></li>
          <li><a href="#q-furniture-unlock">가구 등 아이템은 어떻게 늘어나나요?</a></li>
          <li><a href="#q-furniture-multiple">같은 가구를 여러 개 구매할 수 있나요?</a></li>
          <li><a href="#q-room-shared">방 꾸미기는 파트너의 방에도 반영되나요?</a></li>
          <li><a href="#q-room-pair-ride">2인용 가구를 놓았는데 펫이 한 마리만 올라가요.</a></li>
          <li><a href="#q-furniture-refund">구매한 가구를 취소하거나 반품할 수 있나요?</a></li>
          <li><a href="#q-furniture-request">요청한 가구는 추가되나요?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>❓ 기타</summary>
        <ul>
          <li><a href="#q-skip-question">질문이 어렵거나 기분이 내키지 않을 때는 어떻게 하나요?</a></li>
          <li><a href="#q-ads">불쾌한 광고가 표시되었습니다. 조치해 주실 수 있나요?</a></li>
        </ul>
      </details>
    </li>
  </ul>
</div>

<div class="faq-body" markdown="1">

## 🐾 시작하기 {#getting-started}

### 어떻게 시작하나요? {#q-how-to-start}

다음 순서로 이용하실 수 있습니다.

**초대하는 쪽:**
1. 로그인 후 「새로 시작하기」를 탭
2. 프로필을 입력하고 동물을 선택
3. 첫 번째 질문에 답변
4. 파트너를 초대
5. 튜토리얼 완료 후, 정해진 시간에 두 사람에게 질문이 전달됩니다 💌

**초대받은 쪽:**
1. 「초대 코드로 시작하기」를 탭하고 초대 코드를 입력
2. 프로필을 입력하고 동물을 선택
3. 첫 번째 질문에 답변
4. 튜토리얼 완료 후, 정해진 시간에 두 사람에게 질문이 전달됩니다 💌

### 이름, 성별, 동물 이름은 나중에 변경할 수 있나요? {#q-change-profile}

이름·성별·동물 이름 모두 홈 화면 하단의 「마이페이지」 → 오른쪽 상단 톱니바퀴 아이콘 → 메뉴 화면 설정란의 「기본 설정」에서 변경 가능합니다. 동물의 종류와 색상은 변경할 수 없습니다.

### 알림이 오지 않습니다. 어떻게 해야 하나요? {#q-no-notifications}

기기 설정에서 앱 알림을 ON으로 설정해 주세요.

### 질문이 오지 않습니다. 어떻게 해야 하나요? {#q-no-questions}

파트너가 아직 답변하지 않았을 수 있습니다. 두 사람 모두 답변을 완료한 후 전달 시간이 되면 다음 질문이 전달됩니다.

---

## 📝 일문일답·커플 진단·답변 {#questions}

### 답변 결과는 어떻게 확인하나요? {#q-see-results}

두 사람 모두 답변을 완료한 시점에 서로의 내용이 표시됩니다. 먼저 답변한 경우 상대방이 답변할 때까지 내용은 비공개입니다.

### 실수로 답변했습니다. 다시 할 수 있나요? {#q-edit-answer}

일문일답 답변은 나중에 수정할 수 있습니다. 커플 진단의 답변은 파트너가 답변하기 전이라면 수정할 수 있습니다. 두 사람의 답변이 모두 모인 후에는 수정할 수 없으니, 코멘트 기능이나 직접 대화로 보충해 보세요.

### 커플 진단 답변을 중간에 저장할 수 있나요? {#q-quiz-draft}

커플 진단은 한 문항에 답변할 때마다 중간까지의 답변이 저장되어, 나중에 이어서 답변할 수 있습니다. 커플 진단 목록의 「답변 중인 진단」에서 「이어서」를 탭해 주세요.

※중간까지의 답변은 사용 중인 기기에만 저장됩니다. 로그아웃, 계정 삭제, 앱 재설치, 기기 변경을 하면 사라지니 주의해 주세요.

### 리아모 포인트를 커플 진단 티켓으로 교환할 수 있나요? {#q-quiz-point-exchange}

네. 커플 진단 화면에서 남은 티켓 수를 누르고 '리아모 포인트로 교환'을 선택해 주세요. 두 분이 함께 모은 리아모 포인트로 교환할 수 있고, 교환한 티켓도 두 분이 함께 쓸 수 있어요.

### 답변에 댓글을 달면 상대방에게 알림이 가나요? {#q-comment-notification}

네, 푸시 알림이 전달되며 앱 내에서도 빨간 배지로 표시됩니다.

### 파트너에게는 최신 질문이 왔는데 저한테는 오지 않습니다. {#q-partner-only-question}

오류일 가능성이 있으므로 메뉴의 「문의하기」를 통해 연락해 주시기 바랍니다.

### 과거의 답변과 결과가 표시되지 않습니다. {#q-past-answers-missing}

통신 혼잡으로 일시적으로 표시되지 않는 경우가 있습니다. 잠시 후 다시 실행해 주세요. 하루 기다려도 해결되지 않으면 문의해 주세요.

---

## 📷 앨범(매월의 추억) {#memories}

### 추억 등록은 언제부터 가능한가요? {#q-memory-when}

매월 1일부터 해당 월의 추억을 업로드할 수 있습니다. 홈 화면 하단의 「앨범」 → 「○월의 추억」의 ＋ 버튼에서 등록해 주세요. 월말 무렵에는 홈 화면에 등록을 안내하는 배너가 표시됩니다. 배너는 「기본 설정」의 커플 공통 설정에서 「매달 추억 사진 업로드」를 끄면 표시되지 않습니다.

### 한 번 등록한 추억을 수정할 수 있나요? {#q-memory-edit}

사진과 「한마디」는 수정 가능합니다. 홈 화면 하단의 「앨범」 → 수정할 추억을 선택 후 오른쪽 상단 편집 아이콘을 탭해 주세요. 댓글은 수정할 수 없습니다.

직접 추가한 사진은 사진을 길게 누르면 나오는 메뉴의 「이 사진 삭제」에서도 삭제할 수 있습니다. 파트너가 추가한 사진은 삭제할 수 없습니다.

---

## 📰 두 사람의 소식지 {#monthly-letter}

### 「두 사람의 소식지」가 도착하지 않았어요. 왜 그런가요? {#q-monthly-letter-not-received}

두 사람의 소식지는 두 분의 지난 한 달 동안의 모습을 기록한 것입니다. 지난달 말에 이용을 시작하신 경우 등에는 발행되지 않을 수 있습니다.

### 「두 사람의 소식지」가 계속 휴간이에요. 왜 그런가요? {#q-monthly-letter-suspended}

두 사람의 소식지는 두 분의 지난 한 달 동안의 Riamo 이용 상황에 따라 발행 여부가 결정됩니다. Riamo를 많이 활용하실수록 이야깃거리가 가득한 소식지가 발행되니, Riamo를 꼭 활용해 주세요.

---

## 🛠 설정 및 기능 {#settings}

### 질문이 오는 시간을 변경할 수 있나요? {#q-delivery-time}

커플 중 누구든 변경 가능합니다. 1시간 단위로 설정 가능하며 두 사람에게 공유됩니다. 홈 화면 하단의 「마이페이지」 → 오른쪽 상단 톱니바퀴 아이콘 → 메뉴 화면 설정란의 「기본 설정」 → 커플 공통 설정의 「질문 도착 시간」에서 변경하세요.

새 질문은 두 사람의 답변이 모두 완료된 상태에서 설정한 전달 시간이 되면 도착합니다.

### 로그아웃은 어떻게 하나요? {#q-logout}

홈 화면 하단의 「마이페이지」 → 오른쪽 상단 톱니바퀴 아이콘 → 메뉴 화면 기타란의 「로그아웃」에서 조작 가능합니다. 확인 화면이 표시된 후, 앱 시작 화면으로 돌아갑니다.

### 기기 변경 시 데이터는 어떻게 인계하나요? {#q-transfer-data}

기존 Riamo에서 사용하시던 계정과 동일한 계정으로 로그인하시면, 데이터가 그대로 유지된 상태로 Riamo를 이용하실 수 있습니다.

※ 다른 계정을 사용하신 경우, 별도 계정의 신규 이용이 되오니 주의해 주세요.

- 「Google로 로그인」을 사용하시는 경우, 이전 기기와 새 기기에서 동일한 Google 계정으로 로그인
- 「Apple로 로그인」을 사용하시는 경우, 이전 기기와 새 기기에서 동일한 Apple ID로 로그인
- Apple과 Google을 모두 연동한 경우, 연동된 어느 방법으로 로그인해도 데이터를 인계할 수 있습니다

iPhone과 Android 사이에서 기기를 변경하는 경우에도, 미리 두 가지 로그인 방법을 모두 연동해 두면 새 기기에서 편한 방법으로 로그인할 수 있습니다.

【관련】[Apple과 Google 어느 쪽으로도 같은 계정에 로그인할 수 있나요?](#q-link-sign-in)

【참고】[구독 계약 중에 기기를 변경한 경우, 계약은 이어지나요?](#subscription)

### Apple과 Google 어느 쪽으로도 같은 계정에 로그인할 수 있나요? {#q-link-sign-in}

네, 가능합니다. 지금 이용 중인 Riamo 계정에 다른 로그인 방법(Apple / Google)을 추가(연동)하면, 어느 쪽으로 로그인해도 같은 Riamo 계정을 이용하실 수 있습니다. 지금까지의 답변, 방, 구매한 아이템 등의 데이터도 그대로 유지됩니다.

홈 화면 하단의 「마이페이지」 → 오른쪽 상단 톱니바퀴 아이콘 → 메뉴 화면 고객 지원란의 「계정 관리」 → 「로그인 정보」에서 추가하려는 방법의 「+ 추가」를 탭하고, Apple / Google 화면에서 로그인해 주세요. 「연동됨」으로 표시되면 완료입니다.

※ 최신 버전의 앱에서 이용하실 수 있습니다. 표시되지 않는 경우 앱을 업데이트해 주세요.  
※ iPhone・Android 어느 쪽에서도 추가할 수 있습니다.  
※ 로그인 방법을 추가해도 구독 계약은 App Store / Google Play 계정에 연결된 상태로 유지됩니다. ([구독 계약 중에 기기를 변경한 경우는?](#q-sub-device-change))

### 추가(연동)한 로그인 방법을 해제할 수 있나요? {#q-unlink-sign-in}

죄송하지만, 한 번 추가한 로그인 방법은 나중에 해제하거나 다른 Apple ID / Google 계정으로 변경할 수 없습니다.

연동된 로그인 방법은 모두 같은 Riamo 계정에 로그인하는 데 그대로 사용하실 수 있습니다. 사용하지 않는 방법이 있어도 그대로 두셔도 괜찮습니다.

※ 「Riamo 계정 삭제」는 Apple・Google 연동 해제가 아닙니다. Riamo 계정과 모든 데이터가 삭제되므로, 연동을 해제할 목적으로는 진행하지 마세요.

### 「다른 Riamo 계정에서 사용 중이라 추가할 수 없어요」라고 표시됩니다. {#q-link-used-by-another}

추가하려는 Apple ID / Google 계정으로 이미 다른 Riamo 계정이 만들어져 있는 경우에 표시됩니다. 따로 만들어진 Riamo 계정끼리는 하나로 합칠 수 없습니다.

평소 사용하시는 Riamo 계정에 아직 Riamo에서 사용하지 않은 다른 Apple ID / Google 계정을 추가하시거나, 지금의 로그인 방법으로 계속 이용해 주세요.

### 로그인했더니 새로 시작하는 화면이 나옵니다. {#q-fresh-start-screen}

로그아웃 전・기기 변경 전에 사용하시던 계정과 다른 계정으로 로그인하면, 별도 계정의 신규 이용으로 튜토리얼이 시작됩니다.

이전에 사용하시던 계정과 동일한 계정으로 로그인하시면, 로그인 후 바로 Riamo 홈 화면이 표시됩니다. 홈 화면이 표시되지 않는 경우, 다른 계정으로 로그인되었을 가능성이 있으니 다른 계정으로 로그인을 시도해 주세요.

실수로 새로운 계정으로 시작해 버린 경우, 튜토리얼 오른쪽 상단의 점 세 개(…)에서 로그아웃 또는 계정 삭제를 진행한 후, 계정을 확인하여 다시 로그인해 주세요.

### 동거 여부는 변경할 수 있나요？ {#q-cohabitation}

네, 아래 절차를 따라 변경하실 수 있습니다.

홈 화면 하단의 「마이페이지」 → 오른쪽 상단 톱니바퀴 아이콘 → 메뉴 화면 설정란의 「기본 설정」 → 커플 공통 설정의 「동거 여부」

변경 후 맞이하는 배달 시간부터 새로운 동거 여부에 해당하는 질문이 전달됩니다.

### 기념일에 미래 날짜를 설정할 수 있나요? {#q-future-anniversary}

죄송합니다. 현재는 미래 날짜를 설정하실 수 없습니다.

---

## 📅 기념일 {#anniversary}

### 삭제하거나 이름을 변경할 수 없는 기념일이 있습니다. 왜인가요? {#q-fixed-anniversary}

연애 기념일·본인 생일·파트너 생일·Riamo를 시작한 날, 이 4개는 기본 기념일로 자동 생성되기 때문에 삭제하거나 이름을 변경할 수 없습니다.

### 기념일의 순서를 변경하고 싶습니다. {#q-anniversary-order}

기념일은 다가오는 날짜가 가까운 순서대로 자동 정렬되며, 수동으로 순서를 변경할 수 없습니다.

---

## 💌 메시지 카드 {#message-card}

### 보낸 메시지 카드를 삭제하거나 편집할 수 있나요? {#q-card-edit}

보낸 메시지 카드는 파트너가 열기 전이라면, 카드를 열어 「내용 수정하기」에서 내용을 고치거나 「전송 취소」로 취소할 수 있습니다. 파트너가 연 후에는 수정·취소할 수 없습니다.

예약 중인 카드는 전송 전이라면 편집·삭제가 가능합니다(표지 사진 변경 포함).

### 파트너와 멀리 떨어져 살고 있습니다. 메시지 카드의 배달 시간은 어느 시간대를 기준으로 설정되나요? {#q-card-timezone}

메시지 카드의 예약 전송 시간은 받는 상대방의 시간대가 적용됩니다. 예를 들어 8:00에 도착하도록 설정하면, 상대방의 현지 시간 8:00에 전달됩니다.

---

## 🚪 탈퇴 및 페어 해제 {#account}

### 탈퇴 또는 계정 삭제는 어떻게 하나요? {#q-delete-account}

Riamo에서는 "탈퇴"가 아니라, 계정 삭제를 통해 절차를 진행하실 수 있습니다. 아래의 경로를 통해 앱 내에서 계정을 삭제하실 수 있습니다.

홈 화면 하단의 「마이페이지」 → 오른쪽 상단 톱니바퀴 아이콘 → 메뉴 화면 고객 지원란의 「계정 관리」 → 「Riamo 계정 삭제」

계정을 삭제하면 답변이나 추억 등의 데이터는 즉시 삭제되며, 구매한 아이템을 포함해 복구할 수 없으니 주의해 주세요. 두 사람의 데이터도 삭제되므로 파트너도 Riamo를 이용할 수 없게 됩니다. 또한, 구독을 계약한 경우 자동으로 해지되지 않습니다. 별도로 해지 절차를 진행해 주시기 바랍니다.

※ 계정 삭제는 Apple・Google 연동 해제가 아닙니다. 로그인 방법은 해제할 수 없으니 양해 부탁드립니다.

【관련】[구독을 해지하려면 어떻게 해야 하나요?](#q-sub-cancel)  
【관련】[추가(연동)한 로그인 방법을 해제할 수 있나요?](#q-unlink-sign-in)

### 페어를 해제하려면 어떻게 하나요? {#q-unpair}

Riamo는 페어 사용을 전제로 하며, 【페어 해제】가 아닌 탈퇴(계정 삭제)로 안내드리고 있습니다.

【관련】
- [파트너가 계정을 삭제하면 어떻게 되나요?](#q-partner-deleted)
- [탈퇴 또는 계정 삭제는 어떻게 하나요?](#q-delete-account)

### 파트너가 계정을 삭제하면 어떻게 되나요? {#q-partner-deleted}

Riamo는 페어 사용을 전제로 하며, 파트너의 계정 삭제 후에는 페어 구성원 단독으로 이용하실 수 없습니다.

파트너가 계정을 삭제하면 두 사람의 데이터는 삭제됩니다. 페어 사용자의 앱에는 「파트너의 계정이 삭제되었습니다」라는 화면이 표시됩니다. 새로운 페어로 이용을 시작하려면 「삭제 후 재가입하기」에서 본인의 계정을 삭제한 뒤 다시 가입해 주세요. 또한, 구독을 계약한 경우 계정을 삭제해도 자동으로 해지되지 않습니다.

예를 들어 A씨와 B씨 커플의 경우 아래와 같은 상태가 됩니다.
- A씨가 계정 삭제를 수행
- B씨의 Riamo에 파트너의 계정이 삭제되었다는 내용과, 향후 이용이 불가능해지므로 B씨의 계정 삭제 동의를 요청하는 화면이 표시됨

---

## 💳 구독 {#subscription}

### 구독으로 어떤 기능을 사용할 수 있나요? {#q-sub-features}

다음과 같은 기능을 이용하실 수 있습니다.

- 광고 없이 앱 이용 가능
- 커플 진단 테마를 공개할 수 있는 「티켓」을 매월 지급
- 하고 싶은 것 커스터마이징 가능
- 매월의 추억에 등록할 수 있는 사진 수 UP
- 달성한 하고 싶은 것에 등록할 수 있는 추억 수 UP
- 리아모 포인트가 2배로 쌓입니다（미션 보상은 제외）

현재 Riamo는 β판으로 공개 중이며, 여러분의 의견 등을 바탕으로 정식 버전을 향해 제공 기능이나 요금 설정을 조정하고 있는 단계입니다. 원하시는 기능 등이 있으시면 앱 내 「의견 보내기」를 통해 부담 없이 의견을 보내주세요.

### 두 사람 모두 구독해야 하나요? {#q-sub-both}

아니요, 한 명만 구독해도 두 사람 모두 유료 기능을 이용하실 수 있습니다.

### 구독 중인 플랜이나 다음 갱신일은 어디에서 확인할 수 있나요? {#q-sub-contract}

홈 화면 하단의 「마이페이지」 → Riamo 플러스 배너의 「구독 내용 보기」에서 플랜·요금·다음 갱신일 등을 확인하실 수 있습니다. 파트너가 구독 중인 경우에는 다음 갱신일이 표시되지 않습니다.

### 구독을 해지하려면 어떻게 하나요? {#q-sub-cancel}

해지 절차는 구독하신 Google Play 또는 App Store에서 진행합니다. Riamo 앱의 마이페이지 → 「구독 내용 보기」 → 「플랜 관리」에서도 스토어의 관리 화면을 열 수 있습니다. 자세한 내용은 아래 페이지를 확인해 주세요.

- [Google Play에서 정기 구독 해지, 일시 중지, 변경하기（Google Play 도움말 센터）](https://support.google.com/googleplay/answer/7018481)
- [Apple에서 구독 해지 절차（Apple 지원）](https://support.apple.com/ko-kr/118428)

### 해지하면 바로 유료 기능을 사용할 수 없게 되나요? {#q-sub-cancel-timing}

기간 도중에 해지한 경우에도 다음 갱신일까지는 유료 기능을 이용하실 수 있습니다. 예: 7월 31일까지의 계약인 경우, 7월 29일에 해지해도 31일까지 이용하실 수 있습니다.

### 이용 중이던 유료 기능（커플 진단 답변 결과나 추가한 하고 싶은 것 카테고리 등）은 해지 후 열람할 수 없나요? {#q-sub-after-cancel}

공개한 커플 진단은 해지 후에도 계속 확인하실 수 있습니다. 보유하고 계신 티켓도 해지로 인해 소멸되지 않습니다. 단, 구독 계약 중에 생성한 하고 싶은 것 카테고리는 해지 후 카테고리로 필터링할 수 없게 됩니다. 해당 카테고리에 포함되어 있던 하고 싶은 것은 삭제되지 않으며, '전체'에서 계속 확인하실 수 있습니다.

### 구독 계약 중에 기기를 변경한 경우, 계약은 이어지나요? {#q-sub-device-change}

구독 계약 정보는 Riamo 로그인 계정이 아닌, 구매 시 사용한 App Store / Google Play 계정에 연결되어 있습니다. 기기 변경 후에는 구매 시와 동일한 계정으로 App Store / Google Play에 로그인한 후, 구독 구매 화면의 【구매 복원】을 시도해 보세요.

※ 다른 OS（Android → iOS / iOS → Android）간에는 구독 이관이 불가능합니다. 이 경우 구매 당시 스토어에서 구독을 해지한 후, 새로운 OS의 스토어에서 다시 구매해 주세요.

- [Google Play 정기구독 해지·일시중지·변경（Google Play 도움말 센터）](https://support.google.com/googleplay/answer/7018481)
- [Apple에서 구독 해지 절차（Apple 지원）](https://support.apple.com/ko-kr/118428)

### 구독 중인데 유료 기능이 작동하지 않습니다. {#q-sub-not-working}

구독 계약 정보는 Riamo 로그인 계정이 아닌, 구매 시 사용한 App Store / Google Play 계정에 연결되어 있습니다. 스토어 계정이 구독을 계약한 계정인지 확인해 주세요. 구독을 계약한 계정임에도 불구하고 유료 기능을 이용할 수 없는 상태라면, 번거로우시겠지만 앱의 마이페이지 오른쪽 상단 톱니바퀴 아이콘 → 메뉴 화면 고객 지원란의 【문의하기】를 통해 지원팀에 연락해 주시기 바랍니다.

---

## 🎟 친구 추천 쿠폰 {#referral}

### 친구 추천 쿠폰은 어디에서 입력할 수 있나요? {#q-referral-where}

앱을 시작할 때 나오는 「친구 추천 쿠폰이 있나요?」 화면에서 입력할 수 있습니다. 입력하지 않았더라도 페어가 된 후 30일 이내라면 메뉴의 「친구 추천 쿠폰 입력」에서 나중에 입력할 수 있습니다.

### 쿠폰을 입력했는데 티켓을 받지 못했습니다. {#q-referral-not-received}

다음 사항을 확인해 주세요.

- 티켓은 파트너와 페어가 되었을 때 지급됩니다. 쿠폰을 입력하는 것만으로는 지급되지 않습니다
- 쿠폰은 페어가 된 후 30일 이내에만 입력할 수 있습니다
- 혜택은 커플당 1회까지 받을 수 있습니다. 파트너가 이미 입력한 경우에는 수령 완료로 표시됩니다
- 두 분의 쿠폰은 사용할 수 없습니다

### 친구를 추천하면 몇 번이든 티켓을 받을 수 있나요? {#q-referral-limit}

추천한 두 분이 티켓을 받을 수 있는 것은 매달 5커플까지입니다. 추천받은 친구 커플에게는 매번 티켓이 지급됩니다.

### 우리 커플의 쿠폰 코드는 어디에서 확인할 수 있나요? {#q-referral-own-code}

메뉴의 「친구 추천하기」에서 확인할 수 있습니다. 추천 문구나 쿠폰 코드 복사, 친구에게 공유하기도 이곳에서 할 수 있습니다.

---

## 🏠 방·숍·리아모 포인트 {#fun}

### 리아모 포인트는 어떻게 모을 수 있나요? {#q-point-earn}

다음과 같은 활동을 하면 리아모 포인트가 쌓입니다.

- 일문일답에 두 사람이 답변: +10pt
- 커플 진단에 두 사람이 답변: +30pt
- 이달의 추억을 앨범에 등록: +15pt（한 사람당 1회씩）
- 초보자 미션 클리어

리아모 포인트는 두 사람이 공유하는 포인트입니다. Riamo 플러스 가입 중에는 획득할 수 있는 포인트가 2배가 됩니다（미션 보상은 제외）.

### 가구 등 아이템은 어떻게 늘어나나요? {#q-furniture-unlock}

모은 리아모 포인트로 숍에서 원하는 가구·벽지·바닥을 구매할 수 있습니다. 숍은 홈 화면 오른쪽 하단의 숍 아이콘에서 들어갈 수 있습니다. 또한 초보자 미션의 선물로 가구를 받을 수도 있습니다.

### 같은 가구를 여러 개 구매할 수 있나요? {#q-furniture-multiple}

가구는 같은 것을 여러 개 구매할 수 있습니다. 색상 옵션이 있는 가구도 같은 색상을 반복해서 구매할 수 있습니다. 벽지와 바닥은 색상별로 1개씩 구매할 수 있습니다.

※앱이 최신 버전이 아닌 경우, 색상 옵션이 있는 가구는 색상당 1개까지만 구매할 수 있습니다.

### 방 꾸미기는 파트너의 방에도 반영되나요? {#q-room-shared}

네, 방은 두 사람이 함께 공유합니다. 어느 한 쪽이 방 꾸미기를 저장하면 파트너의 방에도 반영됩니다. 두 사람이 동시에 방 꾸미기를 한 경우에는 나중에 저장한 내용이 반영됩니다.

### 2인용 가구를 놓았는데 펫이 한 마리만 올라가요. {#q-room-pair-ride}

더블 베드나 2인용 소파 같은 2인용 가구를 방의 왼쪽이나 오른쪽 끝에 딱 붙여 놓으면, 두 마리가 올라갔을 때 펫이 화면 밖으로 삐져나가기 때문에 한 마리만 가구 가운데에 올라가도록 되어 있습니다. 두 마리가 함께 올라가길 원하시면 방 꾸미기에서 가구를 방 가운데 쪽으로 조금 옮겨 보세요.

> 펫이 가구에 올라갈지, 어떤 가구에 올라갈지는 앱을 실행할 때마다 바뀝니다. 올라갈 수 있는 가구가 여러 개 있을 때는 그중 하나에만 올라가기 때문에, 항상 두 마리가 함께 올라가는 것은 아닙니다.

### 구매한 가구를 취소하거나 반품할 수 있나요? {#q-furniture-refund}

현재는 구매 취소, 반품, 재판매 기능이 없습니다. 실수로 더 많이 구매한 경우에도 취소할 수 없으니 양해 부탁드립니다.

### 요청한 가구는 추가되나요? {#q-furniture-request}

보내주신 요청은 앞으로의 가구 제작에 참고하겠습니다. 개별 답변이나 추가 약속은 드리기 어려운 점 양해 부탁드립니다.

---

## ❓ 기타 {#other}

### 질문이 어렵거나 기분이 내키지 않을 때는 어떻게 하나요? {#q-skip-question}

무리해서 답변할 필요는 없습니다. 자신만의 속도로 계속해 주세요.

### 불쾌한 광고가 표시되었습니다. 조치해 주실 수 있나요? {#q-ads}

불쾌감을 드려 대단히 죄송합니다. 부적절한 카테고리의 광고가 표시되지 않도록 차단 설정을 적용하고 있으나, 광고주의 앱 자체가 보안 소프트웨어나 AI 도구 등으로 배포되는 경우, 광고 내 표현이 악질적이거나 불안을 조장하는 내용이더라도 사전에 완전히 판별하기 어려운 경우가 있습니다. 번거로우시겠지만 악질적인 광고가 표시된 경우 스크린샷을 캡처하신 후 문의 양식을 통해 연락해 주세요.

광고 표시 및 과금 기능은 앱을 안정적으로 운영하고 더 나은 기능 개발을 지속하기 위해 운영하고 있습니다. 양해 부탁드립니다.

---

## 📮 그래도 해결되지 않을 때는…

메뉴의 「문의하기」를 통해 편하게 연락해 주세요.

</div>
