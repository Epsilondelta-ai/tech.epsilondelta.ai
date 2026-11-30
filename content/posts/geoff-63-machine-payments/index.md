+++
date = '2026-12-01T00:00:00+09:00'
draft = false
title = '고객사의 AI 에이전트가 우리 회사의 지식과 서비스를 건별로 구매하기 시작한다면'
description = '구독과 회원가입 없이 지식·데이터·디지털 업무를 거래하는 머신 페이먼트(Machine Payments) 시대, 경영진이 구분해야 할 상품 단위와 지출 위임, 납품 증빙의 운영 기준을 짚어봅니다.'
tags = ['ax', 'agent', 'machine-payments', 'mpp', 'x402', 'b2b']
authors = ['geoff']
slug = 'machine-payments'
toc = true
images = ['thumbnail.webp']
+++

## 들어가며

우리 회사가 산업별 규제 데이터나 계약서 검토, 혹은 전문 리서치 보고서를 제공하는 B2B 서비스 기업이라고 가정해봅시다. 지금까지는 고객사 담당자가 홈페이지에서 회원가입을 하고 영업팀과 연간 구독 계약을 맺거나 법인카드를 등록한 뒤 API 키를 발급받아 갔습니다. 그런데 고객사들이 사내에 자율 업무 에이전트를 도입하면서 예상치 못한 장면이 벌어집니다. 고객사 에이전트가 심야에 보고서를 작성하다가 우리 회사가 보유한 최신 노무 규정 요약 딱 한 건, 혹은 계약서 세 페이지의 독소 조항 분석 딱 한 번이 필요해졌습니다. 하지만 에이전트가 마주하는 것은 '회원가입 후 연간 견적을 문의하세요'라는 화면입니다. 사람의 개입 없이는 가입도, 카드 등록도 할 수 없으니 에이전트는 작업을 멈추고 다른 경로를 찾아 떠나버립니다.

![심야에 노무 규정 요약을 찾는 에이전트의 화면을 연간 견적 문의 양식이 가로막습니다.](illustration-night-request.webp)

반대로 우리 회사의 기획팀이 외부 전문 데이터를 필요할 때마다 사서 쓰는 에이전트를 운영한다고 가정해봅시다. 에이전트에 한도 없는 법인카드 번호나 마스터 API 키를 통째로 넣어둘 수는 없습니다. 시스템에 로그인되어 있다는 사실이 곧 회사 돈을 마음대로 써도 좋다는 허락은 아니기 때문입니다. 게다가 에이전트가 1달러를 결제했는데 통신이 끊겨 빈 파일만 받아왔다면 그 책임은 어떻게 가려야 할까요? 소프트웨어가 업무 도중 필요한 지식과 디지털 기능을 즉시 조달하는 머신 페이먼트(Machine Payments) 시대, 경영진이 구분해야 할 상품 단위와 지출 위임, 납품 증빙의 기준을 알아보겠습니다.


## 회원가입과 월 구독이라는 문턱이 에이전트에게는 왜 장벽이 될까요?

사람에게 API나 SaaS를 팔 때는 '회원가입 → 요금제 선택 → 카드 등록 → API 키 발급 → 월말 정산'이 당연한 표준이었습니다. 사람은 한 번 계약을 맺으면 몇 달이고 같은 도구를 반복해서 쓰기 때문에 초기 가입 절차를 감수할 수 있었죠. 하지만 일하는 주체가 AI 에이전트로 바뀌면 이 전제가 흔들립니다. [Stripe의 Machine Payments 공식 문서](https://docs.stripe.com/payments/machine)는 기존의 계정 생성과 API 키 발급이 사람의 개입을 요구하기 때문에 에이전트가 작업을 자율적으로 완수하지 못하게 막는다고 문제를 정의합니다. [Cloudflare의 Monetization Gateway 베타 발표](https://blog.cloudflare.com/monetization-gateway-beta/) 역시 월 구독이나 선불 크레딧은 구매자를 몇 개의 고정된 서비스에 묶어두지만 에이전트는 과제를 해결하기 위해 그때그때 새로운 도구와 데이터를 탐색하므로 결제가 요청당·검색당·토큰당 같은 실제 소비 단위와 맞물려야 한다고 설명합니다.

비유하자면 대형마트의 '연간 회원권 데스크'와 고속도로의 '하이패스 요금소'의 차이입니다. 주행 도중 마주치는 유료 터널 한 구간만 통과하려는 자율주행차에 차를 세우고 연간 회원 신청서를 쓰라고 하면 주행은 멈추고 맙니다. 요금소에 진입하는 순간 기계가 통행료를 읽고 위임받은 한도 안에서 즉시 정산한 뒤 통과하는 인터페이스가 필요합니다. [MPP(Machine Payments Protocol) 개요 문서](https://mpp.dev/overview.md)와 [IETF의 Payment HTTP 인증 스킴 초안](https://datatracker.ietf.org/doc/draft-httpauth-payment/)은 웹 표준의 HTTP 402(Payment Required) 응답을 활용해 이 디지털 요금소를 구현합니다. 에이전트가 요청을 보내면 서버가 402 응답으로 가격과 결제수단이 담긴 결제 요구(Challenge)를 돌려줍니다. 에이전트가 결제 자격증명(Credential)을 붙여 재요청하면 정산 후 데이터와 영수증(Receipt)을 내어주는 흐름입니다.

![한 구간만 지나려는 자율주행차가 닫힌 차단기 앞에서 402 결제 요구를 받습니다.](illustration-tollgate.webp)


## 우리 회사의 지식과 서비스를 어떤 단위로 쪼개어 팔 것인가

기계가 즉시 가격을 읽고 구매하는 통로가 열린다면, 회사는 월 구독권 대신 에이전트가 소비하는 최소 업무 단위로 상품을 정의해야 합니다. 현재 공식 문서로 공개된 초기 구현 사례들을 보면 세 가지 과금 단위가 구분됩니다. 하나는 요청 1건 단위입니다. 웹 리서치 인프라를 제공하는 [Parallel의 에이전트 결제 통합 문서](https://docs.parallel.ai/integrations/agentic-payments)와 [출시 발표](https://parallel.ai/blog/tempo-stripe-mpp)를 보면 검색 1회(`/api/search`)와 URL 1개 본문 추출(`/api/extract`)을 각각 0.01달러로 고지합니다. 특히 시간이 걸리는 심층 리서치 작업(`/api/task`)은 건당 0.10달러 또는 0.30달러를 받습니다. 다만 결제는 작업 제출 시점에 한 번만 받고 완료 여부를 확인하는 상태 조회(`/api/task/{run_id}`)는 무료로 분리해 폴링할 때마다 중복 과금이 일어나지 않게 설계했습니다.

다른 하나는 세션과 종량 스트리밍 단위입니다. [Browserbase의 공개 결제 게이트웨이](https://mpp.browserbase.com/)는 원격 브라우저 세션을 시간당 0.12달러로 안내하며 세션 생성과 연장은 유료로, 상태 조회와 종료는 무료로 나눕니다. 사전 총량을 알기 어려운 작업의 경우, [Stripe의 MPP 스트리밍 세션 문서](https://docs.stripe.com/payments/machine/mpp/sessions)가 제시하는 CSV 검증 예제처럼 상한 금액을 먼저 예치해 두고 데이터 한 행을 처리할 때마다 0.001달러씩 계량해 0.01달러 단위로 정산할 수 있습니다. 나머지 하나는 가변 정산입니다. [Cloudflare 베타 사례](https://blog.cloudflare.com/monetization-gateway-beta/)에 소개된 문서 변환 서비스 API2PDF나 [x402 프로토콜 명세 v2](https://raw.githubusercontent.com/x402-foundation/x402/main/specs/x402-specification-v2.md)의 최대 금액 승인(`upto`) 방식처럼, 요청에 들 수 있는 상한 가격을 먼저 알린 뒤 실제 소비한 컴퓨트만큼만 정산하는 구조입니다.

![요청 단위는 리서치 제출처럼 건별로 과금하고 상태 조회는 무료로 둘 수 있습니다. 세션과 스트리밍은 시간이나 처리량을 계량하며, 가변 정산은 상한 내 실제 사용량을 청구합니다.](diagram-billing-units.svg)

물론 공급자들이 유료 게이트웨이를 공개했다는 사실만으로 시장 수요나 매출 성과가 입증되지는 않습니다. 우리 상품을 설계할 때는 결제수단별 최소 금액부터 맞춰야 합니다. [Stripe Machine Payments 문서](https://docs.stripe.com/payments/machine)에 따르면 카드 기반 공유 결제 토큰(SPT)은 최소 결제액이 0.50달러이고 스테이블코인 단건 결제는 0.01 USDC입니다. 또한 [Stripe MPP 세션 문서](https://docs.stripe.com/payments/machine/mpp/sessions)는 정산 시 센트(0.01 USDC) 미만 잔액이 내림 처리되어 소멸(forfeited)될 수 있다고 명시하므로 단가를 정산 단위의 약수로 맞춰야 합니다. 결제 프로토콜은 기밀 데이터 열람 권한이나 데이터의 재판매·모델 학습 허용 여부를 대신 판단해주지 않으므로 단가와 접근 권한 및 사용권 조건을 상품 정의에 함께 묶어야 합니다.


## '로그인한 에이전트'와 '지출을 위임받은 에이전트'는 다릅니다

머신 페이먼트를 검토할 때 흔히 겪는 혼선은 판매자 설정과 구매자 지갑, 그리고 '인증'과 '지출 위임'을 같은 것으로 여기는 데서 옵니다. [Stripe의 MPP 연동 문서](https://docs.stripe.com/payments/machine/mpp)에 나와 있듯 판매자인 우리 회사가 할 일은 비즈니스 프로필(`profile_` ID)을 만들고 서버에서 402 결제 요구를 내보내는 것입니다. 반면 에이전트에 결제 수단을 쥐여주는 구매자 지갑은 별개의 영역입니다. [Link Agent Wallet 문서](https://docs.stripe.com/agentic-commerce/agents/link-agent-wallet)를 보면 Link API는 판매자의 Stripe 비밀키가 아니라 구매 고객을 대리하는 OAuth 토큰으로 동작합니다. 판매자 연동을 마쳤다고 해서 에이전트에 구매 예산이 저절로 생기지는 않습니다.

결제 자격증명은 로그인 신원이 아니라 '범위가 제한된 지출 권한'입니다. 카드 결제를 연결하는 [공유 결제 토큰(SPT) 판매자 문서](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens?agent-seller=seller)를 보면, SPT는 특정 판매자 프로필에 한정된 사용 허가로서 최대 금액과 만료 시각이 묶여 있습니다. 판매자가 토큰을 저장해 두었다가 임의로 재과금하는 설정(`setup_future_usage`)은 거부됩니다. 또한 [Link Agent Wallet 결제 가이드](https://docs.stripe.com/agentic-commerce/agents/link-agent-wallet/use-link-wallet-pay-online)와 [Stripe의 에이전트 결제 블로그](https://stripe.com/blog/giving-agents-the-ability-to-pay)에 따르면, 현재 Link 지갑은 에이전트가 구매 맥락을 적어 지출 요청을 올릴 때마다 사람이 30분 안에 승인해야 합니다. 한도 내 자율 집행은 향후 계획 단계입니다. 사람 개입 없는 고빈도 과금은 [MPP 에이전트 지출 관리 가이드](https://mpp.dev/guides/managing-agent-spend.md)의 Tempo 지갑처럼 일일 한도와 허용 수취인, 만료일을 묶은 온체인 위임 서명키(access key)를 전제로 합니다.

![요청 주체의 신원은 별도로 검증합니다. 지출 위임은 허용 수취인, 한도와 만료를 확인하고 병렬 요청이 같은 예산을 쓰지 않도록 정산 전에 예산을 예약합니다.](diagram-delegated-spend.svg)

따라서 판매자 입장에서 결제가 들어왔다는 사실은 구매자 지갑이 그 금액을 승인했다는 뜻일 뿐입니다. 에이전트의 신원이 검증되었다는 뜻은 아니므로 신원 확인이 필요하면 [MPP 신원 확장 문서](https://mpp.dev/extensions/identity.md)가 안내하듯 별도 검증을 요구해야 합니다. 반대로 우리 회사가 구매 에이전트를 운영한다면, 여러 도구를 병렬 호출할 때 같은 예산을 중복 사용하지 못하도록 별도 정책 서버에서 허용 판매자와 한도를 확인하고 예산을 원자적으로 예약한 뒤 정산하는 통제 층을 두어야 합니다.


## 결제 영수증은 '납품 완료 증명서'가 아닙니다

기계 고객은 응답이 늦어지거나 연결이 끊기면 즉시 재시도를 반복합니다. 프로토콜은 우선 결제 단계의 위변조와 재사용을 막는 장치를 둡니다. [MPP Challenge 명세](https://mpp.dev/protocol/challenges)와 [Credential 명세](https://mpp.dev/protocol/credentials.md)는 요청 본문 해시(`digest`)와 조건을 암호학적으로 묶고 결제 자격증명을 단 한 번만 수락하도록 요구합니다. 다중 서버 환경에서는 자격증명 재사용을 막기 위해 공유 `AtomicStore`를 쓰라고 [Stripe MPP 세션 문서](https://docs.stripe.com/payments/machine/mpp/sessions)가 안내합니다. [Stripe x402 통합 문서](https://docs.stripe.com/payments/machine/x402)는 트랜잭션 해시를 멱등성 키(`idempotencyKey`)로 써서 동일 온체인 거래의 중복 기록을 방지합니다.

결제가 성공하면 서버는 [MPP 영수증 명세](https://mpp.dev/protocol/receipts)에 따라 `Payment-Receipt` 헤더에 PaymentIntent ID나 트랜잭션 해시 같은 참조 번호를 돌려줍니다. 하지만 이 영수증 헤더는 선택 사항일뿐더러 돈이 결제되었다는 기록일 뿐, 약속한 분석 결과나 문서 처리가 정상 납품되었다는 보증이 아닙니다. 결제 직후 분석 엔진이 오류를 내거나 통신이 끊겼을 때의 실패·환불 처리도 경로마다 다릅니다. [MPP FAQ](https://mpp.dev/faq.md)는 결제 검증 실패 시 과금되지 않는다고 설명합니다. 반면 [x402 명세 v2](https://raw.githubusercontent.com/x402-foundation/x402/main/specs/x402-specification-v2.md)에는 온체인 확인 대기 중인 비종결 상태(`settlement_pending`)가 있어 재시도 전 대조가 필요합니다. 환불 또한 [MPP 환불 문서](https://mpp.dev/extensions/refunds.md)가 밝히듯 단일 자동 규약이 없어서 Stripe 경로는 Refunds API로, 온체인 단건 결제는 검증 시 기록한 지불자 주소로 직접 송금합니다. [Stripe 스테이블코인 문서](https://docs.stripe.com/payments/stablecoin-payments)에 따라 스테이블코인은 카드망과 같은 분쟁(dispute)을 지원하지 않습니다.

결국 분쟁과 이중 과금을 막으려면 프로토콜 위에 회사의 '납품 원장'을 별도로 설계해야 합니다. 납품 원장은 프로토콜의 강제 규격이 아니라 실무 운영을 위한 제안입니다. 하나의 구매 ID 아래에 결제 참조 번호, 입력 해시, 약관·단가 버전, 작업 상태(`결제 확인 → 결과 준비 → 결과 제공`), 성공 수량과 산출물 해시, 무료 재조회 URL을 묶어 기록해 두십시오. 그래야 결제 후 연결이 끊겨 에이전트가 재요청을 보낼 때 추가 과금 없이 기존 결과를 재전달하고 부분 실패 시 약정된 환불 기준을 명확히 적용할 수 있습니다.

![MPP 결제 검증 실패는 미과금이며 x402 정산 대기 건은 재시도 전에 대조합니다. 납품 원장은 구매 ID에 결제 참조와 납품 상태를 연결해 기존 결과를 무료로 재전달하거나, 미납품과 부분 실패 시 약정과 결제 경로에 따라 환불을 처리할 수 있게 합니다.](diagram-delivery-ledger.svg)


## 2026년 말 현재 어디까지 와 있고, 한국 기업은 무엇부터 따져봐야 할까요?

글로벌 표준화 움직임은 빠릅니다. 2026년 3월 Stripe와 Tempo의 [MPP 발표](https://stripe.com/blog/machine-payments-protocol)에 이어 7월에는 [Linux Foundation 산하 x402 Foundation이 공식 운영을 개시](https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications)하며 글로벌 결제·IT 기업들과 함께 국내의 카카오페이, 헥토파이낸셜 등 40개 회원사가 참여했습니다. 하지만 기술 발표나 재단 참여 사실을 당장 우리 회사가 상용으로 쓸 수 있다는 뜻으로 오해해서는 안 됩니다. 실제 Stripe 연동 문서를 보면 [MPP](https://docs.stripe.com/payments/machine/mpp)·[세션](https://docs.stripe.com/payments/machine/mpp/sessions)(`2026-07-29.preview`), [x402](https://docs.stripe.com/payments/machine/x402)(`2026-05-27.preview`), [SPT](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens?agent-seller=seller)(`2026-09-30.preview`) 모두 프리뷰 API 버전 헤더를 요구합니다. [Stripe Directory](https://docs.stripe.com/directory)나 미국 내로 제한된 [Cloudflare Monetization Gateway](https://blog.cloudflare.com/monetization-gateway-beta/) 역시 프리뷰·클로즈드 베타 단계입니다.

특히 한국 기업은 지역 가용성을 정확히 봐야 합니다. 2026년 12월 현재 [Stripe의 SPT 지원국 목록](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens?agent-seller=seller)과 [스테이블코인 수취 국가](https://docs.stripe.com/payments/stablecoin-payments) 어디에도 한국(KR) 판매자 계정은 없습니다([Stripe 한국 결제수단 안내](https://docs.stripe.com/payments/countries/korea)는 해외 가맹점이 한국 소비자 결제를 받는 기능입니다). 구매자 도구인 [Link Agent Wallet](https://docs.stripe.com/agentic-commerce/agents/link-agent-wallet/use-link-wallet-pay-online)도 미국·캐나다 고객 한정입니다. 따라서 지원 국가에 해외 법인과 Stripe 계정을 둔 글로벌 SaaS 기업이라면 샌드박스에서 에이전트 전용 과금 경로를 시범 검증해 볼 수 있고 국내 법인 중심의 B2B 기업이라면 [MPP 결제수단 문서](https://mpp.dev/payment-methods.md)가 안내하듯 결제망에 중립적인 `402 결제 요구 → 자격증명 → 영수증` 구조와 사내 납품 원장·예산 예약 아키텍처를 선불 크레딧이나 내부 정산 체계 위에서 먼저 정비해 두는 것이 현실적인 출발점입니다.

![공개 문서와 초기 구현에서 결제 규격을 확인하고 실제 적용 전 판매자 계정과 구매자 지갑의 지원 지역 및 프리뷰 접근 조건을 확인합니다. 이용 조건에 따라 샌드박스나 선불 크레딧과 내부 정산으로 검증합니다.](diagram-korea-readiness.svg)


## 나가며

AI 에이전트가 사내 문서를 읽는 데 그치지 않고 외부의 지식과 기능을 직접 조달하는 주체로 나서고 있습니다. 이 변화 앞에서 경영진이 던져야 할 질문은 어떤 결제 모듈을 붙일까가 아닙니다. 우리 회사의 지식과 업무 역량 중 무엇을 기계가 즉시 사갈 수 있는 단위로 쪼갤 것인가, 에이전트에 어디까지 지출을 위임하고 통제할 것인가, 그리고 결제 영수증과 실제 결과물을 연결하는 납품 원장을 어떻게 설계해 신뢰를 증명할 것인가입니다.

![서비스 운영팀이 건별로 팔 상품과 지출 위임 조건을 검토하고 납품 원장의 기록을 결제 영수증과 대조합니다.](illustration-operations-review.webp)

우리 조직의 전문 데이터와 서비스를 에이전트가 거래할 수 있는 상품 단위로 재설계하거나, 에이전트의 지출 통제와 납품 원장 아키텍처를 어떻게 세워야 할지 고민하고 계신다면 엡실론델타가 함께해 드리겠습니다. 기술의 실제 성숙도와 국내외 적용 조건을 냉정하게 짚어보고 여러분의 비즈니스에 맞는 현실적인 AX 전략과 에이전트 운영 인프라를 설계해 드립니다. 언제든지 [contact@epsilondelta.ai](mailto:contact@epsilondelta.ai)로 편하게 메일 주시면 여러분 조직을 위해 최선을 다해 도와드리겠습니다.
