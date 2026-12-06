# [리얼월드 암호학] 손으로 푸는 대칭 암호화

> XOR 암호에서 출발해 8비트 블록 암호를 손으로 돌리고, ECB·CBC·CTR 모드의 차이와 약점을 종이 위에서 확인한다.

DAY 04에서는 AES-ECB의 세 블록이 똑같이 나오는 것과, CBC의 IV를 고쳐 금액이 바뀌는 것을 **출력으로** 봤다. 여기서는 블록 암호 한 대를 손으로 돌려 그 두 현상을 **직접 만든다**.

장난감 블록 암호의 이름은 TB8이다. 블록 하나가 한 글자(1바이트)다.

컴퓨터는 쓰지 않는다. 펜과 종이, 그리고 커닝 페이퍼만 있으면 된다. 장난감 크기로 줄였지만 구조는 진짜 알고리즘과 같다. 아래 그림은 실습지를 위에서부터 차례로 자른 것이다. 실습지를 열어 노란 칸을 채우며 따라오면 된다. 정답은 글 맨 아래에 있다.

- **[▶ 브라우저에서 실습지 열기](https://claude.ai/artifact/8FjsQuqYf9sL21oX76rrAg)** (빈칸에 입력하면 자동 채점)
- **[▶ Colab에서 검산 노트북 실행](https://colab.research.google.com/github/JimProKing/symmetric_encryption_study/blob/main/practice.ipynb)** (손으로 푼 값을 코드로 확인)
- 깃허브 레포 (인쇄용 `worksheet.html`, 설명서 `guide.md`, 노트북 `practice.ipynb`): https://github.com/JimProKing/symmetric_encryption_study
- 책: 《리얼월드 암호학》 4장 인증 암호화
- 소요 시간: 약 70분 (Part별로 끊어도 된다)

![대칭 암호화 실습지 표제](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/title.png)

## 커닝 페이퍼

계산하는 내내 펴 두는 표다. 실습지 맨 위에 있다.

![커닝 페이퍼: 표기 규칙과 참고표](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/cheatsheet.png)

## Part A. XOR 암호 (일회용 패드)

암호화의 가장 작은 부품은 XOR이다. 같은 키를 두 번 XOR하면 원래대로 돌아온다.

### 3-1. XOR로 암호화하고 복호화한다 `[직접 조작]`

![공정 3-1: XOR로 암호화하고 복호화한다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-1.png)

> **왜:** 키가 평문만큼 길고, 완전히 무작위이고, 한 번만 쓰이면 이 암호는 절대 깨지지 않는다(일회용 패드). 문제는 그 세 조건이다.

### 3-2. 키를 재사용하면 무엇이 새는지 본다 `[공격자 역할]`

![공정 3-2: 키를 재사용하면 무엇이 새는지 본다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-2.png)

> **왜:** 한쪽 평문을 알거나 짐작하면 다른 쪽이 바로 나온다. 3-8의 CTR 모드에서 논스를 재사용하면 정확히 이 일이 벌어진다.

## Part B. 장난감 블록 암호 TB8

짧은 키로 긴 데이터를 지키려면 뒤섞는 기계가 필요하다. 8비트 블록, 8비트 키(`3C`), 2라운드짜리를 돌린다.

### 3-3. 라운드 키 3개를 만든다 `[직접 조작]`

![공정 3-3: 라운드 키 3개를 만든다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-3.png)

> **왜:** AES도 키 하나를 키 스케줄로 늘려 라운드마다 다른 키를 쓴다.

### 3-4. 한 블록을 암호화한다 `[직접 조작]`

![공정 3-4: 한 블록을 암호화한다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-4.png)

> **왜:** 키 더하기 → 치환 → 섞기의 반복. AES의 AddRoundKey → SubBytes → ShiftRows/MixColumns와 같은 뼈대다(SP 네트워크).

### 3-5. 거꾸로 돌려 복호화한다 `[직접 조작]`

![공정 3-5: 거꾸로 돌려 복호화한다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-5.png)

> **왜:** 해시(01 모듈)는 일부러 되돌릴 수 없게 만들었고, 암호는 키가 있으면 되돌릴 수 있게 만든다.

## Part C. 운영 모드: ECB, CBC, CTR

블록 암호는 한 블록만 처리한다. 평문 `LOL`(4C 4F 4C) 세 블록을 세 가지 방법으로 암호화하고 비교한다.

### 3-6. ECB: 블록마다 따로 암호화한다 `[직접 조작]`

![공정 3-6: ECB: 블록마다 따로 암호화한다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-6.png)

> **왜:** DAY 04에서 ECB로 암호화한 그림의 윤곽이 보이던 이유다.

### 3-7. CBC: 앞 암호문을 섞어 넣는다 `[직접 조작]`

![공정 3-7: CBC: 앞 암호문을 섞어 넣는다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-7.png)

### 3-8. CTR: 블록 암호로 키 스트림을 만든다 `[직접 조작]`

![공정 3-8: CTR: 블록 암호로 키 스트림을 만든다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-8.png)

> **왜:** CTR은 블록 암호를 XOR 암호의 키 생성기로 쓴다. 같은 키에 같은 논스를 다시 쓰면 키 스트림이 같아져 3-2의 키 재사용과 똑같이 깨진다. AES-GCM의 암호화 부분이 이 CTR이다.

### 3-9. CBC 암호문을 키 없이 조작한다 `[공격자 역할]`

![공정 3-9: CBC 암호문을 키 없이 조작한다](https://raw.githubusercontent.com/JimProKing/symmetric_encryption_study/main/img/step_3-9.png)

> **왜:** 암호화는 기밀성만 준다. 변조를 막으려면 MAC을 함께 써야 하고(02 모듈), 그 둘을 한 번에 묶은 것이 AEAD다(DAY 05).

## 코드로 검산하기 (주피터 노트북)

손으로 푼 값을 Python으로 확인하고, 글자와 키를 바꿔 가며 실험하는 노트북이다. 실습지의 ①~⑥ 단계를 같은 순서로 출력한다. 표준 라이브러리만 쓰고, 실행 결과가 저장되어 있어 깃허브에서 그대로 읽을 수도 있다.

- **[▶ Colab에서 바로 실행](https://colab.research.google.com/github/JimProKing/symmetric_encryption_study/blob/main/practice.ipynb)**
- [깃허브에서 보기](https://github.com/JimProKing/symmetric_encryption_study/blob/main/practice.ipynb)

노트북 차례:

- 0. 장난감 블록 암호 TB8 정의
- 1. XOR 암호와 키 재사용 (공정 3-1, 3-2)
- 2. 라운드 키와 한 블록 (공정 3-3 ~ 3-5)
- 3. ECB, CBC, CTR (공정 3-6 ~ 3-8)
- 4. CBC 비트 뒤집기 (공정 3-9)
- 5. 손 실습에 없던 것 두 가지
- 6. 진짜와 비교: AES
- 7. 직접 해 보기

## 장난감과 진짜의 차이

| | 이 실습 (장난감) | 실제 | 같은 점 |
|---|---|---|---|
| 블록 크기 | 8비트 | AES: 128비트 | 고정 크기 블록을 키로 뒤섞는 치환 |
| 키 크기 | 8비트 | 128 / 192 / 256비트 | 키 스케줄로 라운드 키를 만든다 |
| 라운드 수 | 2 | 10 / 12 / 14 | 키 더하기 → 치환 → 섞기의 반복, 마지막 라운드는 섞기 생략 |
| S-box | 4비트 (16칸) | 8비트 (256칸) | 유일한 비선형 부품 |
| 섞기 | 두 글자 자리 바꿈 + XOR | ShiftRows + MixColumns | 한 글자의 변화를 전체로 퍼뜨린다 |
| 모드 | ECB / CBC / CTR | 같음. 실전은 GCM (CTR + 인증) | 모드의 구조는 블록 크기와 무관하게 똑같다 |

## 정리

- XOR 암호는 키를 한 번만 쓰면 완벽하고, 두 번 쓰면 무너진다.
- 블록 암호는 키 더하기, 치환, 섞기를 반복하는 되돌릴 수 있는 기계다.
- ECB는 패턴을 흘린다. CBC와 CTR은 IV나 논스로 패턴을 숨긴다.
- CBC도 CTR도 변조는 못 막는다. 실전의 기본 선택은 AEAD(AES-GCM, ChaCha20-Poly1305)다.

> **함정:** "암호화했으니 안전하다"는 생각. 3-9에서 본 대로 인증 없는 암호문은 공격자가 원하는 방향으로 고칠 수 있다.

---

## 정답

직접 계산한 뒤에 본다. 처음 어긋나는 칸을 찾아 그 칸부터 다시 계산한다.

### 3-1. XOR로 암호화하고 복호화한다

|  | 1번째 바이트 | 2번째 바이트 |
|:-:|:-:|:-:|
| 평문 `HI` | **48** | **49** |
| 키 | A7 | 3E |
| 암호문 = 평문 ⊕ 키 | **EF** | **77** |
| 암호문 ⊕ 키 | **48** | **49** |

**보여야 하는 것:** 암호문 = `EF 77`, 다시 XOR하면 `48 49` = `HI`.

### 3-2. 키를 재사용하면 무엇이 새는지 본다

|  | 1번째 바이트 | 2번째 바이트 |
|:-:|:-:|:-:|
| 평문 `NO` | **4E** | **4F** |
| 두 번째 암호문 | **E9** | **71** |
| 암호문1 ⊕ 암호문2 | **06** | **06** |
| 평문1 ⊕ 평문2 | **06** | **06** |

**보여야 하는 것:** 아래 두 줄이 같다. 키가 상쇄되어 평문끼리의 XOR이 그대로 드러난다.

### 3-3. 라운드 키 3개를 만든다

| 만들 키 | 출발 | 앞뒤 바꾸기 | S-box | ⊕ 상수 = 라운드 키 |
|:-:|:-:|:-:|:-:|:-:|
| K1 | K0 = 3C | **C3** | **4B** | **4A** |
| K2 | K1 | **A4** | **F9** | **FB** |

**보여야 하는 것:** K0 = `3C`, K1 = `4A`, K2 = `FB`. 이 세 값을 커닝 페이퍼 여백에 적어 둔다.

### 3-4. 한 블록을 암호화한다

| 평문 | ① ⊕K0 | ② S-box | ③ 섞기 | ④ ⊕K1 | ⑤ S-box | ⑥ ⊕K2 = 출력 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| `L` = 4C | **70** | **DC** | **C1** | **8B** | **38** | **C3** |

**보여야 하는 것:** E(4C) = `C3`

### 3-5. 거꾸로 돌려 복호화한다

| 암호문 | ① ⊕K2 | ② 역S-box | ③ ⊕K1 | ④ 역섞기 | ⑤ 역S-box | ⑥ ⊕K0 = 출력 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| C3 | **38** | **8B** | **C1** | **DC** | **70** | **4C** |

**보여야 하는 것:** ⑥ = `4C` = `L`. 모든 단계가 되돌릴 수 있는 연산이라 키만 있으면 정확히 돌아온다.

### 3-6. ECB: 블록마다 따로 암호화한다

| 평문 | ① ⊕K0 | ② S-box | ③ 섞기 | ④ ⊕K1 | ⑤ S-box | ⑥ ⊕K2 = 출력 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| `O` = 4F | **73** | **DB** | **B6** | **FC** | **24** | **DF** |

|  | 블록 1 (`L`) | 블록 2 (`O`) | 블록 3 (`L`) |
|:-:|:-:|:-:|:-:|
| ECB 암호문 | **C3** | **DF** | **C3** |

**보여야 하는 것:** ECB 암호문 = `C3 DF C3`. 같은 평문 블록이 같은 암호문 블록이 되어 `L_L` 패턴이 그대로 보인다.

### 3-7. CBC: 앞 암호문을 섞어 넣는다

| 블록 | 평문 | 앞 암호문 (IV) | 입력 = 평문 ⊕ 앞 | ① ⊕K0 | ② S-box | ③ 섞기 | ④ ⊕K1 | ⑤ S-box | ⑥ ⊕K2 = 출력 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 · `L` | 4C | 99 | **D5** | **E9** | **1E** | **EF** | **A5** | **F0** | **0B** |
| 2 · `O` | 4F | **0B** | **44** | **78** | **D3** | **3E** | **74** | **D9** | **22** |
| 3 · `L` | 4C | **22** | **6E** | **52** | **06** | **66** | **2C** | **64** | **9F** |

**보여야 하는 것:** CBC 암호문 = `0B 22 9F`. 같은 `L`인데 1번째와 3번째 블록이 다르다.

### 3-8. CTR: 블록 암호로 키 스트림을 만든다

| 논스‖카운터 | ① ⊕K0 | ② S-box | ③ 섞기 | ④ ⊕K1 | ⑤ S-box | ⑥ ⊕K2 = 출력 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| A0 | **9C** | **E4** | **4A** | **00** | **CC** | **37** |
| A1 | **9D** | **E7** | **79** | **33** | **BB** | **40** |
| A2 | **9E** | **E1** | **1F** | **55** | **00** | **FB** |

|  | 블록 1 | 블록 2 | 블록 3 |
|:-:|:-:|:-:|:-:|
| 평문 | 4C | 4F | 4C |
| 키 스트림 | **37** | **40** | **FB** |
| CTR 암호문 = 평문 ⊕ 키 스트림 | **7B** | **0F** | **B7** |

**보여야 하는 것:** 키 스트림 = `37 40 FB`, CTR 암호문 = `7B 0F B7`.

### 3-9. CBC 암호문을 키 없이 조작한다

| 항목 | 값 |
|:-:|:-:|
| 차이 = `4C ⊕ 4D` | **01** |
| IV′ = `99` ⊕ 차이 | **98** |

| 암호문 블록 1 | ① ⊕K2 | ② 역S-box | ③ ⊕K1 | ④ 역섞기 | ⑤ 역S-box | ⑥ ⊕K0 = 출력 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0B | **F0** | **A5** | **EF** | **1E** | **E9** | **D5** |

| 항목 | 값 |
|:-:|:-:|
| ⑥ ⊕ IV′ = 수신자가 얻는 평문 (16진수) | **4D** |
| 그 글자 | **M** |

**보여야 하는 것:** 수신자는 오류 없이 `M`을 받는다. 키 없이 평문을 원하는 대로 바꿨다.

---

- 브라우저 실습지: [실습지 열기](https://claude.ai/artifact/8FjsQuqYf9sL21oX76rrAg)
- 검산 노트북: [Colab에서 실행](https://colab.research.google.com/github/JimProKing/symmetric_encryption_study/blob/main/practice.ipynb)
- 실습지, 설명서, 노트북 원본: https://github.com/JimProKing/symmetric_encryption_study
