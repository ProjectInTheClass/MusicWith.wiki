## SpotifyAPI
현재 인증 정보를 가지고, Request 에 필요한 token 을 추가하고, Response 를 Data 형태로 받아옵니다.

## Spotify
- Spotify의 Web API 를 통해서 정보를 가져옵니다.
- 정보를 여러 개 가져와야 할 경우 한 번에 최대 15개씩 가져옵니다.

### SpotifyArtist
- Request 에 요청한 Artist 에 대한 name을 가져옵니다.

### SpotfiyPlaylist
- Request 에 요청한 playListId 에 해당하는 Playlist 정보를 가져옵니다.
- image, name, Playlist 내부 track 에 대한 정보를 가져옵니다.

### SpotfiyRecommend
- Request 에 요청한 현재 Spotify 에서 추천하는 Playlist 들을 가져옵니다.

### SpotfiySearch
- Request 에 요청한 검색어에 대한 Track 들을 가져옵니다.

### SpotfiyTrack
- Request 에 요청한 trackId 에 해당하는 track 정보를 가져옵니다.
- image, name, artists, album, songUrl 에 대한 정보를 가져옵니다.

### SpotfiyUser
- 현재 Spotify 계정에 대한 User 의 정보를 가져옵니다.
- name, image, playlists 에 대한 정보를 가져옵니다.