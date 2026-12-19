## 배지혁

AI를 실제 업무에 붙여 현장에서 돌아가는 서비스로 만듭니다.<br>
요구를 듣고 화면과 기능을 정하는 일부터 배포와 운영까지 맡습니다.

[포트폴리오](https://qowlgur121.github.io) &nbsp;&nbsp; [qowlgur121@gmail.com](mailto:qowlgur121@gmail.com)

<br>

### 지금 하는 일

<img src="https://qowlgur121.github.io/img/gh_hanrye.png" alt="사진에서 나무를 골라 조치를 정하는 화면과, 고른 나무만 바꾼 예상 사진을 원본과 비교하는 화면">

**탐방로 조망 수목 검토 서비스** &nbsp;<sub>바이코 &nbsp; 2026.11 ~ &nbsp; 국립공원공단 한려해상국립공원동부사무소 시범운영 중</sub>

탐방로 전망을 가리는 나무를 정비하려면 담당자가 현장 사진과 나무 조사표와 보존 기준을 함께 놓고 나무마다 벌목과 가지치기를 정해야 합니다. 그 검토를 웹에서 한 번에 하도록 만든 서비스입니다. 사진 속 나무와 난간 같은 시설의 경계는 SAM 3가 잡습니다. 수종은 BioCLIP이 후보를 보이고 담당자가 확정합니다. 근원직경 판정에서 고른 나무만 바꾼 정비 뒤 예상 사진과 결재 보고서까지 차례로 이어집니다. 판정과 보고서는 600개가 넘는 자동 시험과 CI로 확인합니다.

<sub>Python &nbsp; FastAPI &nbsp; PyTorch &nbsp; SAM 3 &nbsp; BioCLIP &nbsp; SQLite &nbsp; Naver Cloud</sub>

<br>

### 만든 것

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://qowlgur121.github.io/img/gh_sales.png" alt="실제 주문 목록 화면">
      <br><br>
      <b>판매 운영 에이전트</b> &nbsp;<sub>개인 &nbsp; 2026.09 ~ 10</sub>
      <p>판매자 40곳이 넘는 시장에 가장 늦게 혼자 들어갔습니다. 가격과 광고 실험은 AI 에이전트에게 맡기고 돈이 나가는 발주와 발송은 정해진 코드만 하도록 나눴습니다. 첫날 20건이던 주문을 6일째 하루 <b>1,378건</b>까지 키웠고 그날 추적한 경쟁 상품 판매의 70% 이상을 가져왔습니다.</p>
      <sub><a href="https://github.com/qowlgur121/order-fulfillment-guard">핵심 로직 공개 예제</a> &nbsp; Python &nbsp; SQLite &nbsp; systemd</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://qowlgur121.github.io/img/gh_opencontext.png" alt="AI 코딩 에이전트가 MCP 도구로 사내 문서를 찾는 화면">
      <br><br>
      <b><a href="https://github.com/OpenContextAI/open-context">OpenContext</a></b> &nbsp;<sub>3인 팀 &nbsp; 2025.08 ~ 12</sub>
      <p>회사 문서를 밖으로 보내지 않고 AI 코딩 에이전트가 MCP로 찾아 쓰는 사내 검색 서버입니다. 에이전트가 요약 목록을 먼저 보고 필요한 원문만 가져가게 했습니다. 팀에 제안하고 PRD와 API 명세를 쓰며 기획과 설계를 맡았습니다.</p>
      <sub>Java &nbsp; Spring Boot &nbsp; Elasticsearch &nbsp; MCP</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://qowlgur121.github.io/img/gh_jh.png" alt="여러 코딩 에이전트의 요청이 맥락 묶음, 정본, 검증 게이트를 거쳐 기록되는 구조">
      <br><br>
      <b>JH Agent OS</b> &nbsp;<sub>개인 &nbsp; 2026.02 ~ 현재</sub>
      <p>코딩 에이전트 여러 개를 동시에 쓰면 서로 다른 파일을 읽고 서로의 작업을 덮어씁니다. 에이전트들이 같은 사실과 규칙을 보고 검증을 통과한 변경만 기록하게 하는 층을 만들어 매일 씁니다.</p>
      <sub>Python &nbsp; Git &nbsp; JSON</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://qowlgur121.github.io/img/gh_chat.png" alt="복지 상담 챗봇이 가까운 시설을 안내하는 화면">
      <br><br>
      <b>복지 AI 상담 챗봇</b> &nbsp;<sub>3인 팀 팀장 &nbsp; 2025.09 ~ 12</sub>
      <p>새 사업마다 재학습해야 했던 전북특별자치도사회서비스원 챗봇을 매일 새벽 바뀐 사업만 반영하는 RAG로 바꿨습니다. 복지사업 <b>1,809건</b>과 시설 <b>18,319곳</b>을 찾아 답합니다.</p>
      <sub><a href="https://www.youtube.com/watch?v=Ax1rKphqf8U">시연 영상</a> &nbsp; FastAPI &nbsp; LangChain &nbsp; pgvector</sub>
    </td>
  </tr>
</table>

문제를 어떻게 풀었는지는 [포트폴리오](https://qowlgur121.github.io/#problems)에 더 자세히 적어 두었습니다.
