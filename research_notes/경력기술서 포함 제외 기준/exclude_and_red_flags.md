# 경력기술서에서 빼야 할 것과 검토자·면접관이 보는 레드 플래그

조사일: 2026-10-21. 도구 호출 약 18회. 한국 대형 IT사(토스·당근·카카오 등)가 직접 쓴 "서류 평가 기준" 1차 자료는 거의 찾지 못했다. 한국 쪽은 현직 면접관 개인 글(카카오 이남희, 한빛+), 커뮤니티(OKKY), 채용 플랫폼 블로그(서치라이트)가 대부분이다. 영어 쪽은 Tech Interview Handbook, Gergely Orosz 인터뷰(2020), Exodata 스크리닝 가이드(2026), Blind 정리(2025)를 확인했다. 아래에서 "공통 합의"는 독립된 출처 3곳 이상, "단일 출처"는 1곳에서만 확인된 내용이다.

## Q1. 검토자들이 빼라고 하는 내용은 무엇인가 (구현 디테일, 기술 나열, 팀 성과, 근거 없는 수치, 과장, 상투구, 개인정보, 무관한 경력)

### Takeaway
여러 출처가 공통으로 빼라고 하는 것은 다섯 가지다. (1) 맥락 없이 늘어놓은 기술 스택, (2) 결과 없이 업무만 적은 문장("~개발, ~유지보수"), (3) 회사명·기간·직함만 있는 경력, (4) 지원 직무와 관계없는 경력과 많은 프로젝트, (5) 상투적인 자기소개와 형용사. "근거 없는 수치"는 빼라는 대상이라기보다 면접에서 반드시 검증받는 대상으로 다뤄진다(Q2 참고). "완벽히/보장" 같은 단정 표현을 직접 다룬 출처는 찾지 못했다.

### Cited Findings
**기술 스택 나열 (공통 합의)**
- 채용공고 기술을 그대로 옮기거나 써본 기술을 빽빽하게 적으면 주력 기술과 경험이 한눈에 보이지 않는다. — [서치라이트, 개발자 경력기술서 예시(2026-06-04)](https://blog.searchright.net/developer-career-description-examples/)
- 레드 플래그 예시는 "Languages: Python, Go, Java, TypeScript, Rust, C++, Ruby, PHP"다. 스킬 목록에만 있고 프로젝트 서술에는 나오지 않는 기술은 얕은 경험일 가능성이 높다고 본다. — [Exodata, Red Flags in Technical Resumes (2026-02-20)](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)
- 모든 기술에 같은 수준("expert/advanced")을 표기하는 것도 레드 플래그로 꼽는다. — [Exodata (2026-02-20)](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)
- 키워드를 채워 넣은 스킬 목록과 오래된 기술은 빼라고 한다. — [Blind 정리 (2025-08-01)](https://www.teamblind.com/resources/software-engineer-resume-guide-real-advice-from-tech-professionals-on-blind)
- 맥락 없는 기술 나열("long lists of tools without explaining how you used them")을 흔한 실수로 든다. — [Built In, 4 career experts](https://builtin.com/articles/4-career-experts-share-biggest-mistakes-techies-make-their-resumes) (검색 요약 기준이며 본문은 확인하지 못함)

**업무만 적고 결과가 없는 서술 (공통 합의)** 나쁜 예와 좋은 예:
- 탈락 예: "관리자 페이지 구축, 결제 모듈 개발, 사내 어드민 시스템 유지보수" / 합격 예: "중복 알림 발송 방지를 위한 Redis 분산 락 구조 도입 및 어드민 구축" — [서치라이트 (2026-06-04)](https://blog.searchright.net/developer-career-description-examples/)
- Before: "조회 API 개발 및 성능 개선" / After: "페이징 API 조회 성능 개선 … P95 조회 시간을 1.4초에서 0.3초로 단축". Before: "회원가입 화면 개선" / After: "가입 완료율을 9%p 개선" — [서치라이트, 개발자 이력서 예시와 양식 (2026-07-29)](https://blog.searchright.net/developer-resume-examples-template/)
- Weak: "Developed APIs in Node.js." / Strong: "Built and deployed 5 Node.js microservices, reducing API response times by 40% and supporting 2M+ monthly users." — [Blind 정리 (2025-08-01)](https://www.teamblind.com/resources/software-engineer-resume-guide-real-advice-from-tech-professionals-on-blind)
- 형식은 "Accomplishment summary : Action that resulted in quantifiable outcome"을 권하고, 막연한 책임 나열은 피하라고 한다. — [Tech Interview Handbook, Resume](https://www.techinterviewhandbook.org/resume/)
- 레드 플래그 예시는 "Responsible for cloud infrastructure"(범위 불명)다. — [Exodata (2026-02-20)](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)
- "무엇을 했는지 구체적으로 적혀있지 않"은 이력서는 탈락 사유가 된다. — [이남희(카카오 20년 차 면접관), 한빛+ (2025-05-29)](https://www.hanbit.co.kr/channel/view.html?cmscode=CMS9035250446)

**회사명·기간·직함만 있는 경력 (단일 출처, 사례형)**
- 15년 차 지원자의 경력란에 "기간, 회사명, 타이틀이 전부"여서 의사소통 능력이 우려된다고 보고 탈락시켰다. — [OKKY, 개발자 서류 탈락을 시킨 이유 (작성일 미표기)](https://okky.kr/articles/1479146)

**팀 성과와 개인 기여 구분 ("we" vs "I") (공통 합의)**
- "We built a CI/CD pipeline", "We migrated to Azure"처럼 집단 표현을 쓰면 개인 기여가 가려진다. — [Exodata (2026-02-20)](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)
- 개인 성과 대신 팀 성과를 나열하는 것을 흔한 실수로 든다. — [Built In](https://builtin.com/articles/4-career-experts-share-biggest-mistakes-techies-make-their-resumes) (검색 요약 기준)
- 프로젝트 수를 줄이더라도 문제 해결 과정과 기여도를 구체적으로 보여주는 편이 낫다. — [서치라이트 (2026-06-04)](https://blog.searchright.net/developer-career-description-examples/)
- 프로젝트별 기여도를 %로 표기하라는 권고도 있다. — [maily.so developerh](https://maily.so/developerh/posts/1do1w9yxrx6) (검색 요약 기준이며 본문은 확인하지 못함. 단일 출처 의견)

**양보다 선별 (공통 합의)**
- "Do not list all your achievements just to showcase a greater quantity without filtering." 평범한 성과 여러 개보다 좋은 성과 몇 개가 낫다고 한다. — [Tech Interview Handbook](https://www.techinterviewhandbook.org/resume/)
- 5년 차 이상이라도 프로젝트는 "5개 안팎, 많아도 10개 이내"로 추리라고 한다. — [서치라이트 (2026-06-04)](https://blog.searchright.net/developer-career-description-examples/)
- 20년 차 지원자를 "너무 긴 이력 나열" 때문에 탈락시킨 사례가 있다. — [OKKY](https://okky.kr/articles/1479146)
- 중요하지 않은 내용과 TMI(에러 해결 과정 전부 등)를 넣으면 읽는 사람이 지루해한다. 면접관은 대개 현직 개발자이고 짬을 내서 검토한다. — [원티드 이벤트 페이지](https://www.wanted.co.kr/events/22_10_s01_b05) (검색 요약 기준)

**무관한 경력 (공통 합의)**
- 지원 직무와 관련 없는 경험은 빼라고 한다. — [서치라이트 (2026-07-29)](https://blog.searchright.net/developer-resume-examples-template/)
- 지원 회사 업무와 "연관성이 적어 보이는 경력들"을 나열하지 말라고 한다. — [우아한형제들 기술블로그, 구인본 (2017-07-17, 오래된 자료)](https://techblog.woowahan.com/2531/)
- Blind 정리는 시니어의 실수로 "unfocused experience"를 시사하는 무관한 스킬을 넣는 것을 든다. — [Blind (2025-08-01)](https://www.teamblind.com/resources/software-engineer-resume-guide-real-advice-from-tech-professionals-on-blind)

**상투구와 소프트스킬 (공통 합의)**
- "results-driven", "strategic thinker", "innovative leader", "problem solver" 같은 말은 예시가 없으면 군더더기(fluff)로 취급된다. — [Enhancv, 20 Resume Red Flags](https://enhancv.com/blog/what-are-red-flags-on-a-resume/) (검색 요약 기준)
- "you shouldn't bother highlighting soft skills" — [Gergely Orosz 인터뷰, Coding Sans (2020-11-09)](https://alpha.codingsans.com/blog/software-engineer-resume)
- 20년 차 지원자의 "너무 뻔한 자기소개서"가 신입 수준이라 탈락 요인이 됐다. — [OKKY](https://okky.kr/articles/1479146)
- 커버레터에서도 "cliches and standard phrases"는 빼라고 한다. — [Tech Interview Handbook](https://www.techinterviewhandbook.org/resume/)

**내부 용어와 코드명 (공통 합의, 출처 2곳)**
- 설명 없는 사내 용어와 프로젝트 코드명은 빼라고 한다. — [서치라이트 (2026-07-29)](https://blog.searchright.net/developer-resume-examples-template/)
- 맥락 없는 내부 프로젝트명은 피하라고 한다. — [Orosz, Coding Sans (2020-11-09)](https://alpha.codingsans.com/blog/software-engineer-resume)

**개인정보와 형식**
- 주민번호, 성별 같은 불필요한 개인정보는 제외한다. — [우아한형제들 (2017)](https://techblog.woowahan.com/2531/)
- 전체 주소, 사진·로고, 표·텍스트박스는 넣지 않는다. — [Blind (2025-08-01)](https://www.teamblind.com/resources/software-engineer-resume-guide-real-advice-from-tech-professionals-on-blind)
- 현 직장 전화번호·이메일은 쓰지 않는다. — [Tech Interview Handbook](https://www.techinterviewhandbook.org/resume/)

**자격증 나열 (출처 2곳)**
- 자격증 10여 개(절반 이상이 IT)를 보고 "'개발'보다는 '취업'에 더 열심인 사람"으로 판단했다. — [OKKY](https://okky.kr/articles/1479146)
- 프로젝트 경험 없는 자격증은 실무 능력을 확인해 주지 않는다. 6개월 안에 여러 클라우드 자격증을 몰아서 딴 경우도 레드 플래그로 본다. — [Exodata (2026-02-20)](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)

**AI 티 나는 내용 (단일 출처)**
- "AI 도구 의존도 높은 내용"을 성의 부족으로 보는 탈락 사유에 넣는다. — [이남희, 한빛+ (2025-05-29)](https://www.hanbit.co.kr/channel/view.html?cmscode=CMS9035250446)

### Inferences
- 독립된 출처들이 공통으로 짚는 원칙은 "검토자가 6~10초 안에 주력 기술, 본인 기여, 결과를 찾을 수 있어야 한다"는 것이다. 기술 나열, 업무만 적은 문장, 긴 이력, 내부 용어는 모두 이 원칙을 어기기 때문에 빼라는 대상이 된다.
- "완벽히", "보장", "100%" 같은 단정 표현을 직접 금지한 출처는 없었다. 다만 근거 없는 큰 수치를 면접에서 절대값으로 검증한다는 점(Exodata)과 상투적 형용사를 fluff로 본다는 점(Enhancv)을 보면, 단정 표현은 근거를 요구받을 표면이 커진다고 추론할 수 있다. 출처로 확인된 사실이 아니라 추론이다.

### Gaps
- 토스·당근·카카오·네이버·쿠팡·뱅크샐러드의 공식 기술·채용 블로그에서 "서류에서 이런 문장을 걸러낸다"는 1차 자료는 찾지 못했다. 토스 관련 정리 글(inthiswork)은 본문을 불러오지 못해 확인하지 못했다.
- "완벽히/보장" 같은 과장 단정어를 다룬 한국어 출처는 찾지 못했다.
- 유튜브 이력서 리뷰 요약(출처 명시)은 조사하지 못했다.

## Q2. 무엇이 면접에서 "공격 가능한" 문장이 되는가, 면접관은 경력기술서 항목을 어떻게 파고드는가 (꼬리 질문)

### Takeaway
면접관은 이력서 문장을 꼬리 질문의 시작점으로 쓴다. 공격받는 지점은 네 가지로 수렴한다. (1) 큰 수치의 before/after 절대값과 측정 조건, (2) "우리"로 쓴 성과 안에서 본인이 설계·구현·리뷰 중 무엇을 했는지, (3) "왜 그 기술을 골랐고 대안은 무엇이었는지", (4) 스킬 목록에 있지만 프로젝트 서술에 없는 기술. 설명하지 못하면 결과물에 대한 오너십이 없다고 판단된다.

### Cited Findings
- 면접관이 실제로 쓰는 꼬리 질문 예시(원문 인용):
  - 수치: "What were absolute costs before and after that 60% reduction?", "Walk me through the actual deployment cadence before and after.", "What type of requests? What was your specific architectural contribution?" (대상 문장: "Reduced cloud costs by 60%", "Improved deployment frequency by 10x", "Scaled system to handle 1M+ requests/day")
  - 기여: "What was your specific contribution? Which parts did you design versus implement versus review?"
  - 막연한 책임: "Describe one infrastructure decision you personally made in that role — what problem did it solve, what alternatives did you consider, and what was the outcome?"
  - 기술 나열: "Walk me through a significant production project using two of these — what did you build, what constraints shaped your choice, and what would you do differently today?"
  - 숙련도: "Which is strongest, and why? Where would you need ramp-up time?"
  - 자격증: "Describe a production AWS system you designed — what services did you use and why?"
  - 정체된 스택: "How have your architectural approaches or technology choices evolved?"
  - 직함 불일치(이력서 Senior vs LinkedIn 일반): 차이를 설명해 달라고 묻는다.
  - 출처: [Exodata (2026-02-20)](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)
- 같은 출처는 스크리닝을 1차(2~3분, 기본 자격·이력·공백), 2차(5~10분, 기술 리뷰어가 기술 주장·프로젝트 깊이·레드 플래그 점검), 면접 검증(표시해 둔 항목을 질문 소재로 사용) 순서로 제시한다. — [Exodata](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)
- 자기 이력서 내용을 자신 있고 명확하게 말하지 못하면 결과물에 대한 오너십이 없는 것으로 본다. — [Exodata](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/) (검색 요약 기준)
- 꼬리 질문의 시작점은 이력서에 적은 경력과 프로젝트다. 면접관은 서류에 짧게 쓴 경험의 구체적 설명, 겪은 어려움, 해결을 위해 시도한 것을 묻는다. — [brunch @aria-grande, 기술 면접에서 주눅 들지 않으려면](https://brunch.co.kr/@aria-grande/20) (검색 요약 기준, 날짜 미확인)
- 한 신입 회고에서는 "그거 왜 썼어? 그게 저거랑 다른 점이 뭐야?"에 답하지 못했고, 왜 이 기술을 골랐는지와 더 나은 선택지는 없었는지 고민해야 한다고 정리한다. — [brunch, 신입 백엔드 개발자의 면접 회고](https://brunch.co.kr/@312b5fefb78e448/6) (검색 요약 기준)
- 면접관은 이력서뿐 아니라 GitHub와 블로그까지 들어가 보고 질문한다. — 같은 검색 결과 묶음 (velog/brunch 회고, 검색 요약 기준)
- 경력기술서에서는 면접관이 "Action보다 Analyze를 중요하게" 본다. Analyze는 "어떤 선택지를 검토했고, 왜 이 방법을 골랐는가"를 뜻한다(PAAR: Problem, Analyze, Action, Result). 탈락하는 경력기술서는 대부분 실행한 업무만 적혀 있다. — [서치라이트 (2026-06-04)](https://blog.searchright.net/developer-career-description-examples/)
- 차선의 기술을 고른 경험에는 "환경이 다 받쳐 준다면 최고의 방법은 무엇이라고 생각하느냐"가 단골 질문이고, 여기에 잘 답하면 문제없다는 답변이 있다. — [인프런 커뮤니티 Q&A](https://www.inflearn.com/community/questions/1833243) (단일 출처, 답변자 신원 미확인)
- 기술 비교와 선택 근거, 요구사항을 고려한 전략적 선택 과정을 보여주면 더 설득력이 있다. — [인프런 커뮤니티](https://www.inflearn.com/community/questions/1464471) (검색 요약 기준)
- 수치를 잘못 적었다면 면접에서 먼저 인정하고 정확한 수치로 정정하는 것이 낫고, 처음부터 과장하지 않는 것이 최선이다. — [코멘토 Q&A](https://comento.kr/job-questions/모든회사/모든직무/이력서자소서_오기입%20발견%20시%20대처법-625912) (검색 요약 기준, 직무 일반)

### Inferences
- 공격 가능성 체크리스트로 바꾸면 다음과 같다. 각 문장에 대해 ① 절대값 before/after와 측정 조건(무엇을, 어느 구간에서, 어떤 도구로)을 말할 수 있는가 ② 내가 설계·구현·리뷰 중 무엇을 했는가 ③ 검토한 대안과 버린 이유가 있는가 ④ 지금 다시 한다면 무엇을 바꾸겠는가. Exodata의 질문 템플릿이 이 네 축을 그대로 따른다.
- "측정 조건 없는 성과"를 콕 집어 다룬 한국어 출처는 없었다. 다만 "절대값 before/after"와 "어떤 요청인가"를 묻는 질문은 사실상 측정 조건을 묻는 질문이다.

### Gaps
- 한국 대기업 면접관이 경력기술서 항목별로 꼬리 질문을 어떻게 설계하는지 적은 1차 자료(기업 블로그)는 찾지 못했다.
- 꼬리 질문에서 막혔다고 답한 개발자가 66.7%라는 수치가 검색 요약에 나왔지만, 원출처(인프런 강의 페이지로 추정)와 조사 방법을 확인하지 못해 근거로 쓰지 않는다.

## Q3. 기술 디테일은 어디까지가 적당한가 (판단 근거 vs 불필요한 구현 세부)

### Takeaway
출처들이 대체로 일치하는 기준은 이렇다. 이력서에는 문제, 판단, 행동, 결과를 한두 문장으로 남긴다. 상세 구현 과정은 경력기술서나 포트폴리오로 넘긴다. 경력기술서 안에서는 구현 단계보다 "어떤 선택지를 검토했고 왜 골랐는가"(판단 근거)에 무게를 둔다. 너무 기술적인 서술은 1차 검토자(HR·리크루터)에게 오히려 마이너스가 될 수 있다는 의견도 있다.

### Cited Findings
- "이력서에는 문제와 판단, 행동, 결과가 드러나는 한두 문장만 남기고 상세한 구현 과정은 경력기술서나 포트폴리오에서 설명하면 돼요." — [서치라이트 (2026-07-29)](https://blog.searchright.net/developer-resume-examples-template/)
- 경력기술서에서는 Action보다 Analyze(대안 검토와 선택 이유)가 중요하다. — [서치라이트 (2026-06-04)](https://blog.searchright.net/developer-career-description-examples/)
- "A fancy resume with a lot of details can make it hard to spot the key points." 초기 스크리닝에서 이력서 한 장에 쓰는 시간은 "about six seconds"다. — [Orosz, Coding Sans (2020-11-09)](https://alpha.codingsans.com/blog/software-engineer-resume)
- 아이러니하게도 너무 기술적인 서술이 tech 이력서의 큰 실수 중 하나다. 1차 검토자가 엔지니어가 아니라 HR이나 리크루터인 경우가 많기 때문이다. — [Built In](https://builtin.com/articles/4-career-experts-share-biggest-mistakes-techies-make-their-resumes) (검색 요약 기준. 한국 IT사처럼 현직 개발자가 서류를 보는 환경과는 다를 수 있음)
- 한국에서는 대부분의 면접관이 인사팀이 아니라 현직 개발자이고, 짬을 내서 지원서를 보기 때문에 이력서 하나에 10초 이상 눈길을 주기 어렵다. 에러 해결 과정까지 전부 넣는 TMI는 피하라고 한다. — [원티드](https://www.wanted.co.kr/events/22_10_s01_b05) (검색 요약 기준)
- bullet은 2줄 이내로 쓰라고 한다. — [Business Insider, 10 Most Common Mistakes On Tech Resumes](https://www.businessinsider.in/here-are-the-10-most-common-mistakes-on-tech-resumes/articleshow/34124262.cms) (검색 요약 기준, 오래된 기사로 추정)
- 프로젝트는 기술, 역할, 주요 기능, 해결한 기술 과제, 협업 방식을 담되 "심플, 결과 위주로" 쓰라고 한다. — [도도 FE 개발자 이력서 가이드 (작성자·날짜 미표기)](https://dodokyo.github.io/docs/g-em/em-datas/da005)
- 문제해결 사례는 문제 정의 → 원인 → 측정 → 해결책 → 과정 → 평가 → 회고 순서로 쓰라고 한다. — [우아한형제들 (2017)](https://techblog.woowahan.com/2531/)

### Inferences
- 공통 기준을 정리하면, 독자가 "왜 그렇게 판단했는가"를 이해하는 데 필요한 정보(제약, 대안, 선택 이유, 측정 방법)는 판단 근거다. 같은 결론에 이르는 구현 단계, 설정값, 클래스·메서드 수준의 서술은 구현 세부로 분류된다. 출처가 직접 이 선을 그어 준 것은 아니고, 위 출처들(Analyze 강조, 구현 과정은 다른 문서로)을 종합한 추론이다.
- 한국은 현직 개발자가 서류를 보는 경우가 많다(원티드). 따라서 "너무 기술적이면 HR이 못 읽는다"는 영어권 조언보다 "핵심이 묻혀 안 보인다"는 이유가 더 맞는 근거다.

### Gaps
- 디테일 수준의 한계를 문장 수나 단어 수 같은 구체적 기준으로 제시한 출처는 찾지 못했다(bullet 2줄 이내 정도가 유일하다).

## Q4. 토이·사이드 프로젝트, 출시하지 않은 작업, 일부만 맡았는데 "도입/설계"라고 쓰는 것을 검토자는 어떻게 보는가

### Takeaway
경력자에게 토이 프로젝트는 보조 자료다. 토이 프로젝트나 내부 업무 위주의 경력은 오히려 탈락 사유로 언급된다. 일부만 맡았으면서 "도입/설계/주도"라고 쓴 주장은 면접에서 "설계, 구현, 리뷰 중 무엇을 했나"로 바로 검증된다. 직함이나 역할 과장은 레드 플래그로 분류된다.

### Cited Findings
- "토이 프로젝트, 내부 업무 위주의 경험만" 있거나 "유지보수만 해왔다거나 크지 않은 규모의 신규 프로젝트만" 있는 경력은 탈락 요인이 된다. 같은 글은 "'옆그레이드'만 해온 이력서"도 발전 가능성이 없어 보인다고 한다. — [이남희, 한빛+ (2025-05-29)](https://www.hanbit.co.kr/channel/view.html?cmscode=CMS9035250446)
- 경력자라면 Career(경력)에 가장 많은 분량을 두고, 오픈소스나 사이드 프로젝트는 Experiences 섹션에서 보완한다. — [서치라이트 (2026-07-29)](https://blog.searchright.net/developer-resume-examples-template/)
- 연습용 저장소만 보이거나 작동하지 않는 링크는 빼라고 한다. — [서치라이트 (2026-07-29)](https://blog.searchright.net/developer-resume-examples-template/)
- mid/senior에게 프로젝트 섹션은 선택 사항이다. 넣는다면 리더십, 규모, 신기술을 강조하라고 한다. — [Blind (2025-08-01)](https://www.teamblind.com/resources/software-engineer-resume-guide-real-advice-from-tech-professionals-on-blind)
- Orosz는 "What projects have you shipped? What was the impact? How many users have used it?"를 묻는다. 출시와 사용자 임팩트를 기준으로 본다는 뜻이다. — [Coding Sans (2020-11-09)](https://alpha.codingsans.com/blog/software-engineer-resume)
- 일부 역할 검증 질문은 "Which parts did you design versus implement versus review?"다. — [Exodata (2026-02-20)](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)
- 직함 과장(이력서 "Senior DevOps Engineer" vs LinkedIn "DevOps Engineer")은 레드 플래그다. — [Exodata](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/); inflated titles도 레드 플래그로 꼽힌다. — [Blind (2025-08-01)](https://www.teamblind.com/resources/software-engineer-resume-guide-real-advice-from-tech-professionals-on-blind)
- 반대 의견도 있다. Blind 정리는 해당되는 경우 "led", "designed", "architected" 같은 오너십 동사를 성과와 함께 쓰라고 권한다. 핵심 조건은 "when appropriate"다. — [Blind](https://www.teamblind.com/resources/software-engineer-resume-guide-real-advice-from-tech-professionals-on-blind)
- 실패 경험은 "실패 요인은 무엇이고, 무엇을 보강해서 성장했는가"를 중심으로 쓰면 활용할 수 있다. — [이남희, 한빛+ (2025-05-29)](https://www.hanbit.co.kr/channel/view.html?cmscode=CMS9035250446)

### Inferences
- 출시하지 않았거나 운영 기록이 없는 작업은 "몇 명이 썼나, 무엇이 바뀌었나"라는 Orosz식 질문에 답할 수 없다. 그래서 결과(Result) 칸이 비거나 추정치로 채워지고, 이 부분이 공격 지점이 된다. 경력 섹션이 아니라 보조 섹션에 두거나, 결과를 "검증 단계"로 정직하게 표기하는 편이 방어하기 쉽다(추론).
- "도입"과 "설계"는 강한 오너십 동사다. 실제 역할이 구현 일부나 리뷰였다면 그에 맞는 동사를 써야 Exodata식 질문을 견딜 수 있다(추론).

### Gaps
- 출시하지 않은 작업이나 PoC를 경력기술서에 어떻게 표기하는 게 좋은지 직접 다룬 출처는 찾지 못했다.
- "도입/설계" 과장을 한국 면접관이 직접 언급한 1차 자료는 찾지 못했다.

## Q5. 경력 5년 차 이상 개발자에게 흔한 실수

### Takeaway
경력이 쌓일수록 이력이 길어지고 강점이 흐려지는 것이 가장 많이 언급된다. 프로젝트를 다 나열하는 것, 신입 수준의 뻔한 자기소개, 직함·범위가 늘지 않은 옆 이동, 7년째 같은 기술 스택, 운영 경험 없이 개발에만 치우친 경험이 레드 플래그로 꼽힌다.

### Cited Findings
- 5년 차 이상은 프로젝트를 "5개 안팎, 많아도 10개 이내"로 추려야 한다. 시니어의 흔한 실수는 강점이 "넓이가 아니라 애매함"으로 보이는 것이다. — [서치라이트 (2026-06-04)](https://blog.searchright.net/developer-career-description-examples/)
- 20년 차 지원자가 "너무 긴 이력 나열"과 "너무 뻔한 자기소개서"로 탈락한 사례가 있다. 15년 차 지원자는 경력란이 기간·회사·직함뿐이라 탈락했다. — [OKKY](https://okky.kr/articles/1479146)
- 탈락 사유로는 "'옆그레이드'만 해온 이력서", 유지보수만 했거나 작은 신규 프로젝트만 한 경력, 목적 없는 긴 공백기, 운영 경험 부족, 개발에만 치우친 경험이 꼽힌다. 깊이와 전문성 부족, 기술 일관성 없음도 언급된다. — [이남희, 한빛+ (2025-05-29)](https://www.hanbit.co.kr/channel/view.html?cmscode=CMS9035250446)
- 범위가 늘지 않은 같은 직함의 연속(lateral moves)과 2018년과 2025년의 기술 스택이 같은 경우(no evolution)는 레드 플래그다. 6~12개월 단위 이직이 반복되는 것도 마찬가지다. — [Exodata (2026-02-20)](https://exodata.io/red-flags-in-technical-resumes-what-hiring-managers-miss/)
- 시니어의 실수로 무관한 스킬 포함, 임팩트 미정량화, 내용 밀도가 낮은 2페이지 이력서가 꼽힌다. — [Blind (2025-08-01)](https://www.teamblind.com/resources/software-engineer-resume-guide-real-advice-from-tech-professionals-on-blind)
- 경력자 이력서는 2~3페이지가 적당하고 지나치게 긴 것이 가장 흔한 실수라는 의견이 있다. — [Business Insider](https://www.businessinsider.in/here-are-the-10-most-common-mistakes-on-tech-resumes/articleshow/34124262.cms) (검색 요약 기준). 반대로 Tech Interview Handbook은 1페이지 최대를 권한다. — [Tech Interview Handbook](https://www.techinterviewhandbook.org/resume/) (분량 기준은 출처마다 다르다)
- 경력 기간이 길어도 정량 성과가 있는 이력서는 약 15%뿐이다. — [Orosz, Coding Sans (2020-11-09)](https://alpha.codingsans.com/blog/software-engineer-resume) (2020년 발언이며 수치의 근거는 제시되지 않음)

### Inferences
- 5년 차 이상에게 검토자가 묻는 핵심은 "연차에 걸맞게 범위와 깊이가 커졌는가"다. 그래서 같은 유형의 업무를 여러 건 늘어놓는 것보다 범위가 커진 흐름(유지보수 → 설계 판단 → 운영 개선)을 보여주는 소수 항목이 유리하다(추론).

### Gaps
- 국내 대형 IT사가 시니어 서류 평가 기준을 공식적으로 공개한 자료는 찾지 못했다.
- 분량 기준(1페이지 vs 2~3페이지)은 출처 간에 충돌한다. 한국 경력기술서는 이력서와 별도 문서로 더 길어도 된다는 관행이 있지만, 이를 뒷받침하는 출처는 확인하지 못했다.
