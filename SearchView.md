## 소개
검색어를 입력한 후 해당하는 Track 들을 보여주는 View

## 기능
- 처음에 진입하거나 검색하지 않았을 때는 검색어 입력창과 최근 검색어를 보여줍니다.
- 최근 검색어는 RecentSearch Class 를 사용하고 있습니다.
- SearchView 에서 최근 검색어를 삭제할 수 있고, 검색어를 입력할 경우, 최근 검색어에 추가됩니다.
- 검색어를 입력할 경우 해당하는 검색어에 대한 Track들을 Spotify 에서 가져와서 보여줍니다.
- 각 Track 마다 image, title 을 보여줍니다.
- 각 Track 을 클릭할 경우 해당하는 Track에 대한 ControlCore View 가 출력되고, Track 이 재생됩니다.
- 무한 스크롤 기능이 적용되어 있습니다.