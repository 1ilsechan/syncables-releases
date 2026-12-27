<div align="center">

<img src="app/public/icon.svg" width="84" alt="">

# Syncables

**음악에서 킥, 스네어, 멜로디, 저음, 보컬이 나오는 순간을 찾아<br>언리얼 조명과 애프터이펙트 마커로 넣어 주는 도구**

**[설치 파일 내려받기](https://github.com/1ilsechan/syncables-releases/releases/latest)** · [앱](docs/가이드/앱.md) · [언리얼](docs/가이드/언리얼.md) · [애프터이펙트](docs/가이드/애프터이펙트.md)

<img src="docs/images/재생.gif" width="100%" alt="곡을 재생하면 소리마다 불빛이 켜지는 화면">

</div>

## 이렇게 씁니다

<img src="docs/images/흐름.png" width="100%" alt="음원 넣기, 소리 찾기, 듣고 고치기, 보내기의 네 단계">

## 무엇을 할 수 있나

<table>
<tr>
<td width="33%" valign="top"><img src="docs/images/확인하기.png" alt="확인할 점등 목록"></td>
<td width="33%" valign="top"><img src="docs/images/언리얼_조명.png" alt="소리마다 조명을 고르는 화면"></td>
<td width="33%" valign="top"><img src="docs/images/AE_마커.png" alt="AE로 보낼 소리를 고르는 화면"></td>
</tr>
<tr>
<td valign="top"><b>듣고 고치기</b><br>헷갈리는 곳만 골라 물어봅니다. 들어 보고 맞음, 아님을 누르거나 직접 넣고 뺍니다.</td>
<td valign="top"><b>언리얼 조명 켜기</b><br>소리마다 조명을 고르고 순차, 물결, 누적처럼 16가지 배분 방식으로 나눠 켭니다. UDS의 하늘과 번개, 파티클, 카메라도 맞춥니다.</td>
<td valign="top"><b>AE 마커 찍기</b><br>소리마다 마커 레이어를 만듭니다. 최소 세기나 반복 주기로 일부만 골라 찍을 수도 있습니다.</td>
</tr>
</table>

### 마커를 옮기면 깜빡임이 따라옵니다

<img src="docs/images/마커를_읽는_깜빡임.gif" width="100%" alt="애프터이펙트에서 킥 마커 하나를 뒤로 옮기면 빨간 깜빡임도 옮긴 자리에서 켜지는 화면">

애프터이펙트의 **스토리보드** 화면에서 소리마다 색이 다른 깜빡임을 깔아 줍니다. 키를 찍지 않고 레이어가 자기 마커를 읽습니다. 크기, 위치, 이펙트 값도 **마커에 연결**하면 같은 방법으로 움직입니다. 음원이 아직 없으면 BPM이나 프레임 간격으로 박자를 깝니다. [자세히](docs/가이드/애프터이펙트.md#스토리보드-박자를-색으로-보기)

### 가사를 글자로, 여러 레이어를 널 하나로

<img src="docs/images/가사_레이어.png" width="100%" alt="가사를 텍스트 레이어 하나에서 키로 바꾸거나, 줄별 레이어로 만드는 두 가지 방법">

<img src="docs/images/부모_널.png" width="100%" alt="레이어 셋을 선택하고 초록 널 단추를 누르면 editable Null 01이 레이어들의 길이에 맞춰 위에 생김">

### 언리얼 렌더를 AE에 싱크까지 맞춰 깝니다

<img src="docs/images/AE_렌더.png" width="100%" alt="밀린 렌더의 밝은 프레임이 마커보다 늦다가, 렌더 가져오기 뒤에는 마커, 음원과 같은 프레임에 옴">

렌더한 이미지 시퀀스를 고르면 밝기 변화로 몇 프레임 밀렸는지 재고, 맞춘 자리에 음원, 소리별 마커, 가사와 함께 새 컴프로 깝니다. 또렷하지 않으면 값을 적지 않고 까닭을 알려 줍니다. [자세히](docs/가이드/애프터이펙트.md#언리얼-렌더-가져오기)

### 복제한 시퀀스를 한 번에 다시 연결합니다

<img src="docs/images/다시_연결.png" width="100%" alt="복제한 시퀀스의 빨갛게 끊긴 바인딩이 한 번 누르면 지금 레벨의 액터에 이어짐">

레벨과 시퀀스를 복제하면 항목이 모두 빨갛게 끊깁니다. 시퀀서의 **Syncables** 버튼에서 **복제한 시퀀스 다시 연결…** 을 누르면 지금 레벨의 액터에 잇습니다. [자세히](docs/가이드/언리얼.md#복제한-시퀀스-다시-연결하기)

### 카메라와 화면도 박자와 파트에 맞춥니다

<img src="docs/images/카메라와_화면.webp" width="100%" alt="화각, 초점, 조리개, 블룸, 노출, 비네트, 카메라 움직임이 바뀌는 미리보기">

화각, 초점, 조리개, 노출, 블룸과 카메라 움직임을 소리에 맞추거나, 1절은 넓게 후렴은 당겨서처럼 파트별로 정합니다. [자세히](docs/가이드/언리얼.md#카메라와-화면-바꾸기)

### 연출이 막힐 때만 누르는 버튼

<img src="docs/images/연출_아이디어.png" width="100%" alt="연출 아이디어 창: 클랩 전용 색 변화, 멜로디 물결, 역광 조명 4개">

**아이디어 보기**를 누르면 이 곡의 소리와 레벨에 맞는 연출을 셋 골라 보여 줍니다. **담기**를 누르면 보내기 화면에 그대로 채워집니다. 누르지 않으면 아무 말도 하지 않습니다. [자세히](docs/가이드/앱.md#연출-아이디어)

### 보내기 전에 어떻게 보이는지

<img src="docs/images/미리보기.webp" width="100%" alt="밝기, 색, 재질, 오로라, 번개, 움직임, 줌, 파티클이 움직이는 미리보기">

언리얼로 보낼 항목에 마우스를 올리면 무엇이 어떻게 바뀌는지 움직이는 그림으로 보여 줍니다.

### 할 수 있는 것 모두

<img src="docs/images/기능.png" width="100%" alt="앱에서: 다섯 가지 소리를 저절로 찾기, 들으면서 고치기, 크레셴도, 다른 후렴에도 넣기, 바뀐 음원으로 옮기기, 첫 박과 MIDI와 가사, 곡을 파일 하나로 넘기기. 언리얼로: 조명 밝기와 색, UDS의 하늘과 날씨와 번개, 안개와 파티클, 재질과 움직임과 카메라, 음량 따라가기, 깜빡임 붙이기. 애프터이펙트로: 마커 레이어, 깜빡임 붙이기, 마커를 따라오는 깜빡임, BPM으로 박자 깔기, 가사 텍스트 레이어, 레이어 자르기와 맞추기와 타임 리맵, 부모 널, 언리얼 렌더 깔기">

> [!TIP]
> **손으로 만든 키와 마커는 덮어쓰지 않습니다.** 겹치면 멈추거나 먼저 물어봅니다. 음원은 이 컴퓨터에서만 처리하고 어디로도 보내지 않습니다.

새 버전이 나오면 앱이 알려 주고 그 자리에서 업데이트합니다. 불편한 점은 앱의 **건의 보내기**로 바로 보낼 수 있습니다.

## 바로 시작하기

<img src="docs/images/시작.png" width="100%" alt="1 앱 설치, 2 작업 폴더 고르기, 3 분석 도구 설치, 4 음원 끌어다 놓기, 5 언리얼과 AE 연결">

**[설치 파일 내려받기](https://github.com/1ilsechan/syncables-releases/releases/latest)** 에서 `Syncables_…_x64-setup.exe`를 받습니다. 다음 버전부터는 [앱 안에서 업데이트](docs/가이드/앱.md#6-업데이트하기)합니다.


<img src="docs/images/필요한_것.png" width="100%" alt="Windows 11(새 곡 분석에는 NVIDIA 그래픽카드), 언리얼 5.8과 5.9, 애프터이펙트 2025와 2026, 빈 공간 5GB">

## 가이드

<a href="docs/가이드/앱.md"><img src="docs/images/가이드_앱.png" width="32.5%" alt="앱 쓰기: 설치부터 보내기까지, 단축키, 자주 막히는 곳"></a>
<a href="docs/가이드/언리얼.md"><img src="docs/images/가이드_언리얼.png" width="32.5%" alt="언리얼: 조명과 하늘에 키 넣기, 깜빡임 붙이기"></a>
<a href="docs/가이드/애프터이펙트.md"><img src="docs/images/가이드_애프터이펙트.png" width="32.5%" alt="애프터이펙트: 마커, 스토리보드, 가사, 깜빡임, 레이어 맞추기"></a>

## 아직 확인하지 않은 것

- 실제 공연 씬은 하나(복제본)에서만 확인했고, 그 씬에서도 깜빡임 붙이기와, 겹치는 키가 있을 때 멈추는 것만 보았습니다. 조명 밝기 키 넣기와 렌더한 화면의 싱크는 실제 씬에서 확인하지 못했습니다. **공연 프로젝트는 복제본에서 먼저 해 보세요.** 23.976~60fps 시퀀스와 짧은 MRQ 렌더는 시험용 씬에서 확인했습니다.
- AE 패널을 다른 패널 사이에 끼워 넣은(도킹한) 상태. Window 메뉴에 나오는 것과 창으로 띄운 상태는 확인했습니다.
- 한국어판 AE
- 언리얼에서 가중치(Weighted) 탄젠트로 만든 깜빡임: 커브 편집기를 한 번도 열지 않은 트랙에 붙인 뒤 커브 편집기를 열면 모양이 달라질 수 있습니다. 시험하지 않았습니다.

<details>
<summary><b>사용한 분석 모델과 사용 조건</b></summary>

앱의 **분석 도구 설치**를 누르면 공식 배포처에서 받습니다. 설치 파일에는 들어 있지 않습니다.

| 모델 | 사용 조건 |
|---|---|
| [UMX](https://zenodo.org/records/3370486), [UMX-HQ](https://zenodo.org/records/3370489) (Stöter, Liutkus) | MIT |
| [X-UMX-HQ](https://zenodo.org/records/4740378) (Sawata, Uhlich, Takahashi, Mitsufuji) | CC BY 4.0, 출처 표시 필요 |
| [OaF Drums](https://huggingface.co/thebluescreen/oaf-drums-onnx) (The Magenta Authors) | Apache 2.0 |
| [Omnilingual ASR CTC-300M](https://huggingface.co/SajayR/omniasr-ctc-300m-forced-aligner) (Meta). 가사를 자동으로 맞출 때만 받음 | Apache 2.0 |

앱에 들어 있는 프로그램의 사용 조건은 앱과 함께 `THIRD-PARTY-NOTICES.md`로 설치됩니다.

</details>

<div align="center"><sub>by make editable</sub></div>
