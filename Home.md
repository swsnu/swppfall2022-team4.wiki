Welcome to the swppfall2022-team4 wiki!

## Backend Commands
### Create
- python manage.py seed_users -n [#Users]
  - 임의의 유저 데이터를 생성합니다.
- python manage.py seed_chatrooms
  - 존재하는 유저들 사이에 채팅방을 생성합니다.
- python manage.py seed_messages -n [#Messages]
  - 존재하는 채팅방 및 그룹 채팅방에 메시지를 생성합니다.
- python manage.py prepare_tags
  - 사전에 설정된 기본 태그 클래스 및 그 태그들을 생성(준비)합니다.
  - 운동 태그들의 경우 대응되는 information 객체들도 생성합니다.
- python manage.py seed_logs -n [#WorkoutLogs]
  - workout log를 생성합니다.
- python manage.py seed_log_oneday -n [#WorkoutLogs] -i [#UserId] -d [#Date(ex. 2022-12-03)]
  - 특정 일자와 특정 유저에 대해 workout log를 생성합니다.  
  - 유저 ID를 지정하지 않을 경우, 1로 지정됩니다.  
  - 날짜를 지정하지 않을 경우, 오늘 날짜로 지정됩니다.
- python manage.py seed_groups -n [#Groups]
  - Group을 생성합니다. 멤버 요청과 그룹 인증도 함께 생성됩니다.
- python manage.py seed_posts -n [#Posts]
  - 게시글을 생성합니다.
- python manage.py seed_comments -n [#Comments]
  - 댓글을 생성합니다. 기존 댓글이 있다면 확률적으로 이들을 `parent_comment`로 하는 답글을 생성합니다.
### Delete
- python manage.py delete_tags
  - 태그, 태그 클래스를 모두 삭제합니다.
- python manage.py delete_posts
  - 현재 존재하는 모든 게시글을 삭제합니다.
- python manage.py delete_comments
  - 현재 존재하는 모든 댓글 및 답글을 삭제합니다.
- python manage.py delete_groups
  - 현재 존재하는 모든 그룹을 삭제합니다.