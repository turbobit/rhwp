# 도형 앵커와 용지 방향 대조 표본

관련 [PR #9856](https://github.com/edwardkim/rhwp/pull/9856),
[이슈 #9759](https://github.com/edwardkim/rhwp/issues/9759),
[이슈 #9807](https://github.com/edwardkim/rhwp/issues/9807).
본문은 한글 음절을 반복해 만든 합성 자료이며 사각형과 타원만 포함합니다.

한컴 2024 `13.0.0.4225`, Hancom PDF `1.3.0.550`, 원본 용지, 100%, 1-up, 전체 쪽을 사용했습니다. 한컴 출력의 PDF MediaBox는 모두 90×595pt입니다.

| 문서 | 기록된 폭×높이 | 방향 | 한컴 PDF 쪽수 | PDF 본문 글자 수 (공백 제외) |
| --- | --- | --- | ---: | ---: |
| `narrow-portrait.hwp` | 9000×59528 | 세로 | 6 | 1050 |
| `narrow-portrait-converted.hwpx` | 9000×59528 | 세로 | 6 | 1050 |
| `narrow-portrait-grouped.hwpx` | 9000×59528 | 세로 | 6 | 1050 |
| `swapped-dimensions.hwpx` | 59528×9000 | 세로 | 7 | 161 |

`swapped-dimensions.hwpx`는 변환본의 `Contents/section0.xml`에서 `pagePr`의 폭과 높이 두 값만 바꿨습니다. `WIDELY` 방향 값과 다른 ZIP 항목의 내용은 동일합니다. `comparison.png`는 두 한컴 PDF 첫 쪽의 비교입니다. 인쇄 용지 크기가 같아도 폭·높이와 방향이 어긋나는 표본은 오른쪽 본문이 잘립니다.

방향이 일치하는 세 문서는 한컴 PDF에서 두 도형의 윤곽이 모두 3쪽에만 나타납니다. RHWP Native에서 재열어 검증한 그룹 첫 앵커는 866입니다.

## RHWP 현재 PR head 검증

`7112cd2a3b4ca1d465d4b0a519896d44e2ce75c4`의 Native Skia와 새 WASM/Chromium도 파일당 6쪽이며 두 도형은 3쪽에만 나타납니다. `page-comparison.tsv`는 한컴 기준 PDF와 96dpi로 대조한 보조 실루엣 값입니다. Native와 WASM 각각 18쪽에서 최솟값은 98.33%, 98.53%입니다. `page3-comparison.png`에서 도형의 배치와 줄바꿈 차이를 볼 수 있습니다. Native의 도형 앵커·저장 및 재열기 회귀 9건과 대조군 검사 1건이 통과했습니다.
