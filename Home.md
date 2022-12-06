Welcome to the swppfall2022-team4 wiki!

## Backend Commands
- python manage.py seed_users -n [#Users]
  - User를 생성합니다.
- python manage.py seed_chatrooms
  - 현재 있는 User들 사이에서 임의로 채팅방을 생성합니다.
- python manage.py seed_messages -n [#Messages]
  - 현재 있는 채팅방들에 메시지를 생성합니다.
- python manage.py prepare_tags
  - 사전에 설정된 기본 태그 클래스 및 그 태그들을 생성(준비)합니다.
  - 운동 태그들의 경우 대응되는 information 객체들도 생성합니다.
- python manage.py delete_tags
  - 태그, 태그 클래스를 모두 삭제합니다.
- python manage.py seed_posts -n [#Posts]
  - Post를 생성합니다.
- python manage.py delete_posts
  - 현재 존재하는 모든 Post를 삭제합니다.
- python manage.py seed_comments -n [#Comments]
  - Comment를 생성합니다. 기존에 존재하는 Comment가 있다면 확률적으로 이들을 `parent_comment`로 하는 댓글을 생성합니다.
- python manage.py delete_comments
  - 현재 존재하는 모든 Comment를 삭제합니다.
- python manage.py seed_groups -n [#Groups]
  - Group을 생성합니다. 멤버요청과 그룹 인증도 같이 생성됩니다.
- python manage.py delete_groups
  - 현재 존재하는 모든 Group을 삭제합니다.