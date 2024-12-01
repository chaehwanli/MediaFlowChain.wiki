MediaFlowChain의 데이터 모델을 정의하고 관계를 설정하는 과정에서, 영화 제작 흐름에 맞게 데이터를 구조화할 수 있습니다. 예를 들어, **영화(Movie)**, **장면(Scene)**, **캐릭터(Character)**, **스크립트(Script)**, **음악(Music)** 과 같은 주요 모델을 정의하고 이들 간의 관계를 설정하여 데이터베이스의 무결성을 유지하고 활용도를 높일 수 있습니다.

**models.py**

### 1. 주요 데이터 모델 정의

#### `Movie` 모델
- **설명**: 영화에 대한 기본 정보를 저장합니다.
- **필드**:
  - `title`: 영화 제목 (문자열, 최대 길이 100)
  - `description`: 영화 설명 (문자열, 텍스트 형식)
  - `release_date`: 출시일 (날짜 형식)
  - `scenes`: `Scene`과의 일대다 관계
  
```python
from django.db import models

class Movie(models.Model):
    title = models.CharField(max_length=100)
    description = models.TextField()
    release_date = models.DateField()
```

#### `Scene` 모델
- **설명**: 각 장면에 대한 정보를 저장합니다.
- **필드**:
  - `movie`: `Movie`에 대한 외래키, 다대일 관계로 설정
  - `scene_number`: 장면 번호
  - `description`: 장면에 대한 설명
  - `scripts`: `Script`와 일대다 관계
  - `characters`: 장면에 등장하는 캐릭터들 (`Character`와 다대다 관계)
  
```python
class Scene(models.Model):
    movie = models.ForeignKey(Movie, related_name="scenes", on_delete=models.CASCADE)
    scene_number = models.IntegerField()
    description = models.TextField()
```

#### `Character` 모델
- **설명**: 영화에 등장하는 캐릭터에 대한 정보를 저장합니다.
- **필드**:
  - `name`: 캐릭터 이름
  - `personality`: 성격 설명
  - `background`: 캐릭터 배경 정보
  - `scenes`: `Scene`과 다대다 관계 (해당 캐릭터가 등장하는 장면 연결)
  
```python
class Character(models.Model):
    name = models.CharField(max_length=100)
    personality = models.TextField()
    background = models.TextField()
    scenes = models.ManyToManyField(Scene, related_name="characters")
```

#### `Script` 모델
- **설명**: 각 장면에 대한 대본을 저장합니다.
- **필드**:
  - `scene`: `Scene`에 대한 외래키
  - `text`: 대본 내용
  - `character`: 대사를 말하는 `Character`와 다대일 관계
  
```python
class Script(models.Model):
    scene = models.ForeignKey(Scene, related_name="scripts", on_delete=models.CASCADE)
    character = models.ForeignKey(Character, on_delete=models.SET_NULL, null=True)
    text = models.TextField()
```

#### `Music` 모델
- **설명**: 영화나 장면에 배경 음악 또는 효과음을 저장합니다.
- **필드**:
  - `scene`: `Scene`에 대한 외래키
  - `file_path`: 음악 파일 경로
  - `type`: 음악 유형 (배경음악, 효과음 등)
  
```python
class Music(models.Model):
    scene = models.ForeignKey(Scene, related_name="music", on_delete=models.CASCADE)
    file_path = models.FileField(upload_to="music/")
    type = models.CharField(max_length=50)
```

### 2. 데이터 모델 관계도
위 모델 간의 관계는 다음과 같이 요약됩니다:

- **`Movie` - `Scene`**: 일대다 관계. 하나의 영화에 여러 장면이 포함됩니다.
- **`Scene` - `Character`**: 다대다 관계. 여러 캐릭터가 한 장면에 등장할 수 있고, 여러 장면에서 재등장할 수 있습니다.
- **`Scene` - `Script`**: 일대다 관계. 각 장면에 여러 대사가 포함됩니다.
- **`Scene` - `Music`**: 일대다 관계. 각 장면에 여러 개의 배경음악 또는 효과음을 추가할 수 있습니다.

### 3. Django 마이그레이션 적용
정의한 모델을 Django ORM으로 데이터베이스에 적용하려면 다음 명령어로 마이그레이션을 수행합니다:

```bash
python manage.py makemigrations
python manage.py migrate
```

``` bash
(env_mediaflow) PS C:\GitHubRepo\Django\202412_prj> python manage.py makemigrations

Migrations for 'app':
  app\migrations\0001_initial.py
    - Create model Character
    - Create model Movie
    - Create model Scene
    - Create model Script
    - Create model Music
    - Add field scenes to character
(env_mediaflow) PS C:\GitHubRepo\Django\202412_prj> python manage.py migrate       
Operations to perform:
  Apply all migrations: admin, app, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying app.0001_initial... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying auth.0012_alter_user_first_name_max_length... OK
  Applying sessions.0001_initial... OK
```

[Django ORM - Migration Error 대처 방법](2024-11-23-Django-ORM-Migration-Error-대처-방법)