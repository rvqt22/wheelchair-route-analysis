# 3D Wheelchair Route Analysis System for Homes
## 3D 기반 주거 공간 휠체어 이동 경로 분석 시스템

Group 6 · Architectural Computer Programming · SeoulTech

[Open the final app](https://rvqt22.github.io/wheelchair-route-analysis/)

Start with an editable home template, or upload a DXF/DWG floor plan (up to 10 MB). Switch between Standard View and the line-drawn Floor Plan View in either mode. Confirm the wheelchair size and any missing measurements, then review a route and play the 3D simulation. A route result applies to the modeled geometry and entered values; it is not a real-world accessibility certification.

편집 가능한 주거 평면도 템플릿을 선택하거나 DXF/DWG 평면도(최대 10 MB)를 올리세요. 두 모드 모두 기본 보기와 선으로 표시되는 도면 보기를 전환할 수 있습니다. 휠체어 크기와 누락된 치수를 확인한 뒤 경로별 결과와 3D 시뮬레이션을 볼 수 있습니다. 결과는 입력값과 모델을 바탕으로 한 검토이며 실제 접근성 인증이 아닙니다.

- `wheelchair-route-analysis.zip` contains the runnable HTML, assets and third-party notices. Extract it and serve the folder with `python -m http.server 8000`, then open `http://localhost:8000`.
- Opening or refreshing the app returns to Start. To resume, explicitly open a saved plan or a recent check.
- Home drawings are processed in the browser. Recent results are stored on that browser; an exported plan can contain home layout and measurements.
- The recommendation panel offers an optional 11-model photo gallery. The 11 low-resolution manufacturer product photos are included as JPEG previews, so they do not need to be downloaded from a manufacturer while using the app. Model pages are linked on each card; photo credits are in `notices/catalog-photo-credits.html`. The LibreDWG notices and corresponding source remain in `notices/`.
