## 소개
Track 정보, 음악 재생, 조작 등을 관리할 수 있는 View

## 기능
- 특정 Track 이 재생 중일 때 나오는 View 입니다.
- Track 에 대한 title, artist, image 에 대한 정보를 보여줍니다.
- 음악 재생 및 일시 정지, 음악 시간 스크롤 등에 대한 기능이 있습니다.
- sheet modal로 구현된 View 입니다. 처음 나타날 때는 하단 일부를 차지하지만, 위로 올려서 상단 끝까지 늘릴 수 있습니다.
- 상단 끝까지 늘릴 경우, ControlCoreView 밑에 lyricView 와 ChatView 가 나타납니다.
- 하단 밑으로 내릴 경우 ControlCoreView 가 없어지고, 노래 재생이 중단됩니다. 