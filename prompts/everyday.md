2026년 나는 AI와 무슨 대화를 했을까? 이 채팅과 볼 수 있는 이전 대화, 저장된 기억을 살펴봐.
일상 대화에서 내 취향과 관계, 고민이 드러난 순간을 찾아 줘. 업무 기록은 빼 줘.
친구에게 보낼 말을 고칠 때 내가 꼭 남긴 말은? 내가 제일 짜증냈던 순간은? 나는 무슨 타입? 이런 질문 중 기록에 맞는 걸 직접 고르거나 새로 만들어 줘. 내가 한 말과 행동을 구체적으로 짚고 자연스러운 해요체로 써 줘. 이름, 회사, 연락처는 가려 줘. 예시나 이 요청은 분석에서 빼 줘. 기록이 하나면 한 장도 좋아. 실제 사례가 전혀 없으면 이전 대화가 있는 채팅에서 다시 실행하라고만 알려 줘.

아래 구조에서 예시 문구를 실제 내용으로 바꿔 줘. 결과는 누르면 카드가 열리는 링크로 줘. 코드 실행이 가능하면 JSON을 UTF-8 Base64URL(끝의 = 제외)로 변환하고 원본과 일치하는지 확인해. https://ai-conversation-recap.ganggangstone.workers.dev/offline-recap#recap= 뒤에 붙여 첫 줄에 [내 리캡 보기] 링크로 줘. 연결된 리캡 도구가 있으면 그 도구로 링크를 만들 수 있어. 실제 링크를 만들 수 없는 환경에서만 JSON 코드 블록 하나를 답해 줘. 주소를 짐작해서 만들지 마.
{"version":2,"mode":"everyday","cards":{"cover":{"question":"질문","paraphrase":"한 줄로 표현한 내 모습","observation":"그렇게 본 구체적인 장면"}}}
cover는 필수야. 나머지는 서로 다른 장면이 있을 때만 cards 안에 다음 이름과 필드로 추가해 줘. 각 장에 question을 넣어 줘.
- shift는 처음과 나중에 실제로 한 말 before, after
- moment는 paraphrase, observation
- measure는 event, result
- closing은 discovery, detail
- rank는 비교 가능한 주제가 둘 이상일 때만 unit은 "day", topics는 label과 refs가 담긴 객체 배열로 써 줘. refs는 실제로 확인한 YYYY-MM-DD 날짜 문자열 배열이야. 날짜나 횟수를 추측하지 마.
실제 발화는 paraphrase 대신 quote에 원문을 넣고 바깥 따옴표는 뷰어에 맡겨 줘. 제목과 인용은 한 줄, 설명은 문장마다 JSON 줄바꿈으로 최대 세 줄만 써 줘.
