## 배지혁

온톨로지와 AI 에이전트로 현장에서 돌아가는 플랫폼을 만듭니다.<br>
무엇을 만들지 정하는 일부터 개발과 배포와 운영까지 직접 합니다.

[포트폴리오](https://qowlgur121.github.io) &nbsp;&nbsp; [qowlgur121@gmail.com](mailto:qowlgur121@gmail.com)

<br>

### 지금 하는 일

<img src="https://qowlgur121.github.io/img/gh_atlas.png" alt="고객 메일과 회의와 계약서의 원문이 온톨로지로 이어지고 사람이 확정하는 그림">

**Atlas, 온톨로지 기반 전사 AX 플랫폼** &nbsp;<sub>바이코 &nbsp; 2026.12 ~ &nbsp; 개발 중</sub>

회사의 일은 대화와 메일과 문서에 흩어져 있고 왜 그렇게 정했는지는 사람 머리에만 남습니다. 전사 데이터를 하나의 온톨로지로 묶어 AI가 근거와 함께 답하고 사람이 정한 것만 반영하는 플랫폼을 기획하고 개발하고 있습니다. 확정된 값은 온톨로지에서 답하고 맥락은 원문 검색으로 보완하며 답은 주장 단위로 원문과 대조합니다.

<sub>Python &nbsp; FastAPI &nbsp; PostgreSQL &nbsp; pgvector &nbsp; React &nbsp; TypeScript &nbsp; MCP</sub>

<br>

<img src="https://qowlgur121.github.io/img/gh_hanrye.png" alt="사진에서 나무를 골라 조치를 정하는 화면과, 고른 나무만 바꾼 예상 사진을 원본과 비교하는 화면">

**국립공원 AI 수목 경관 의사결정 플랫폼** &nbsp;<sub>바이코 &nbsp; 2026.11 ~ &nbsp; 국립공원공단 한려해상국립공원동부사무소 시범운영 중</sub>

사진 한 장을 넣으면 정비할 나무를 가려내고 정비 뒤 풍경을 보여 주며 결재 보고서까지 만드는 공공 AI 서비스입니다. 0에서 만들어 시범운영까지 이끌고 있습니다. SAM 3로 나무와 시설의 경계를 잡고 수종 모델은 현장 99그루로 검증해 Top-3 정확도를 <b>39%에서 83%</b>로 높였습니다.

<sub>Python &nbsp; FastAPI &nbsp; PyTorch &nbsp; SAM 3 &nbsp; BioCLIP &nbsp; SQLite &nbsp; Naver Cloud</sub>

<br>

### 만든 것

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://qowlgur121.github.io/img/gh_ontos.png" alt="원본이 하나의 지식 그래프로 모이고 필요한 맥락만 조립해 에이전트에 전달하는 구조도">
      <br><br>
      <b>ONTOS</b> &nbsp;<sub>개인 &nbsp; 2026.02 ~ 현재</sub>
      <p>여러 AI 에이전트가 같은 사실과 규칙 위에서 일하게 하는 온톨로지 &amp; 컨텍스트 OS입니다. 멀티 도메인 데이터를 하나의 지식 그래프로 묶고 요청마다 필요한 맥락만 조립해 전달합니다. 사람의 말과 검증된 원본과 AI 추론을 구분하고 검증을 통과한 변경만 기록합니다.</p>
      <sub>Python &nbsp; Git &nbsp; JSON</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://qowlgur121.github.io/img/gh_sales.png" alt="실제 주문 목록 화면">
      <br><br>
      <b>Agentic Commerce</b> &nbsp;<sub>개인 &nbsp; 2026.09 ~ 10</sub>
      <p>AI 에이전트가 시장 점검과 가격, 광고 실험을 맡고 돈이 나가는 발주와 발송은 정해진 코드만 처리하는 커머스 플랫폼입니다. 판매자 40곳이 넘는 시장에 가장 늦게 들어가 첫날 20건이던 주문을 6일째 하루 <b>1,378건</b>까지 키웠고 그날 추적한 경쟁 상품 판매의 70% 이상을 가져왔습니다.</p>
      <sub><a href="https://github.com/qowlgur121/order-fulfillment-guard">핵심 로직 공개 예제</a> &nbsp; Python &nbsp; SQLite &nbsp; systemd</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://qowlgur121.github.io/img/gh_chat.png" alt="복지 상담 챗봇이 가까운 시설을 안내하는 화면">
      <br><br>
      <b>복지 AI 상담 챗봇</b> &nbsp;<sub>3인 팀 팀장 &nbsp; 2025.09 ~ 12</sub>
      <p>새 사업마다 재학습해야 했던 전북특별자치도사회서비스원 챗봇을 매일 새벽 바뀐 사업만 반영하는 RAG로 바꿨습니다. 복지사업 <b>1,809건</b>과 시설 <b>18,319곳</b>을 찾아 답합니다.</p>
      <sub><a href="https://www.youtube.com/watch?v=Ax1rKphqf8U">시연 영상</a> &nbsp; FastAPI &nbsp; LangChain &nbsp; pgvector</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://qowlgur121.github.io/img/gh_opencontext.png" alt="AI 코딩 에이전트가 MCP 도구로 사내 문서를 찾는 화면">
      <br><br>
      <b><a href="https://github.com/OpenContextAI/open-context">OpenContext</a></b> &nbsp;<sub>3인 팀 &nbsp; 2025.08 ~ 12</sub>
      <p>회사 문서를 밖으로 보내지 않고 AI 코딩 에이전트가 MCP로 찾아 쓰는 사내 검색 서버입니다. 에이전트가 요약 목록을 먼저 보고 필요한 원문만 가져가게 했습니다. 팀에 제안하고 PRD와 API 명세를 쓰며 기획과 설계를 맡았습니다.</p>
      <sub>Java &nbsp; Spring Boot &nbsp; Elasticsearch &nbsp; MCP</sub>
    </td>
  </tr>
</table>

문제를 어떻게 풀었는지는 [포트폴리오](https://qowlgur121.github.io/#problems)에 더 자세히 적어 두었습니다.
