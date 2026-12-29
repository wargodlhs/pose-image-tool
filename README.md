# 원하는 포즈로 이미지 만드는 도구

참조 이미지에서 자세만 뽑아, 같은 자세의 다른 캐릭터를 그리는 Colab 튜토리얼입니다.

## 도구 설명

1. OpenPose가 참조 이미지에서 관절을 찾아 뼈대 그림을 만듭니다.
2. 뼈대 그림과 프롬프트를 FLUX.2-klein 4B에 넣어 같은 자세의 새 이미지를 만듭니다.

뼈대 그림은 ControlNet이 아니라 참조 이미지로 들어갑니다. 무료 T4 GPU에서 돌도록 4비트로 압축한 GGUF 모델을 ComfyUI로 실행합니다.

## 사용법

1. `pose_tool.ipynb`를 Colab에서 열고 런타임 유형을 T4 GPU로 바꿉니다.
2. `samples/`의 `pose_01.png`와 `pose_02.png`를 Colab에 올리고 셀을 위에서부터 차례로 실행합니다. 처음에는 모델 약 11GB를 내려받습니다.
3. 결과는 Colab의 `/content/outputs/`에 저장됩니다. 세션이 끝나면 지워지므로 내려받아 둡니다.

노트북은 포즈 2(`POSE_ID = "02"`)로 저장되어 있습니다. 포즈 1로 바꾸려면 `POSE_ID`를 `"01"`로 고친 뒤 참조 이미지, 포즈 추출, 프롬프트, 생성 셀을 차례로 다시 실행합니다. 새 포즈를 더할 때는 프롬프트 셀의 `POSES`에 자세 설명도 추가합니다.

## 테스트 결과

| | 참조 포즈 | `spaghetti` | `woman` | `polar_bear` |
|---|---|---|---|---|
| 포즈 1 | <img src="samples/pose_01.png" width="150"> | <img src="samples/output_01_spaghetti_seed0.png" width="150"> | <img src="samples/output_01_woman_seed0.png" width="150"> | <img src="samples/output_01_polar_bear_seed0.png" width="150"> |
| 포즈 2 | <img src="samples/pose_02.png" width="150"> | <img src="samples/output_02_spaghetti_seed0.png" width="150"> | <img src="samples/output_02_woman_seed0.png" width="150"> | <img src="samples/output_02_polar_bear_seed0.png" width="150"> |

- 포즈 1(원반 던지기): 세 장 모두 자세가 맞았습니다. 다만 옥구슬은 공중에 떴고, 북극곰은 사람으로 나왔습니다.
- 포즈 2(한 손을 들고 서기): 세 장 모두 자세가 맞고 물건도 손에 쥐었습니다. 든 손은 뼈대보다 조금 높습니다.

자세한 관찰은 노트북 마지막 셀에, 프롬프트 전문은 [prompts.md](prompts.md)에 있습니다.

## 한계

- 뼈대를 참고만 하므로 관절 위치가 정확히 고정되지는 않습니다.
- 뼈대에 손가락 정보가 없어 물건을 던지거나 쥐는 동작이 어긋날 수 있습니다.
- 사람이 아닌 캐릭터도 몸이 사람처럼 그려지는 경향이 있습니다.
- 시드 하나(0)로만 시험했습니다.

## 참조 이미지

- `pose_01.png`: 원반 던지는 사람 조각상
- `pose_02.png`: 한 손을 들고 서 있는 사람 조각상
