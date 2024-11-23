### Django ORM 소개와 예제

Django ORM(Object-Relational Mapping)은 데이터베이스 작업을 Python 코드로 간단하게 수행할 수 있도록 지원하는 Django의 핵심 기능입니다. ORM은 SQL 문을 작성하지 않고 데이터베이스를 Python 객체로 다룰 수 있게 해줍니다.

---

### 주요 특징
1. **모델 클래스**: 데이터베이스 테이블을 Python 클래스로 정의.
2. **쿼리셋 API**: 데이터베이스에서 데이터를 조회, 추가, 수정, 삭제하기 위한 고수준 API 제공.
3. **DB 독립성**: ORM은 다양한 데이터베이스 엔진(MySQL, PostgreSQL, SQLite 등)을 지원하며, 데이터베이스 변경 시 최소한의 코드 수정만 필요.

---

### 1. 모델 정의
**모델 클래스**는 Django에서 데이터베이스 테이블을 표현합니다.

#### 예제 코드 (`models.py`):
```python
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)

class Book(models.Model):
    title = models.CharField(max_length=200)
    publication_date = models.DateField()
    author = models.ForeignKey(Author, on_delete=models.CASCADE)

    def __str__(self):
        return self.title
```

#### 설명:
- `CharField`: 문자열 저장. `max_length`는 최대 길이 지정.
- `EmailField`: 이메일 형식의 문자열 저장.
- `ForeignKey`: 다른 모델과의 관계를 설정.
- `on_delete=models.CASCADE`: Author가 삭제되면 관련된 Book도 삭제.

---

### 2. 데이터베이스 마이그레이션
모델 정의 후 데이터베이스에 테이블을 생성하려면 마이그레이션을 수행합니다.

#### 명령어:
1. **마이그레이션 파일 생성**:
   ```bash
   python manage.py makemigrations
   ```
2. **데이터베이스 적용**:
   ```bash
   python manage.py migrate
   ```

---

### 3. 데이터 생성
ORM을 사용해 데이터를 추가할 수 있습니다.

#### 예제 코드:
```python
from myapp.models import Author, Book

# Author 생성
author = Author.objects.create(name="J.K. Rowling", email="jkrowling@example.com")

# Book 생성
book = Book.objects.create(title="Harry Potter", publication_date="1997-06-26", author=author)
```

---

### 4. 데이터 조회
데이터를 검색하기 위해 쿼리셋 API를 사용합니다.

#### 단일 객체 조회:
```python
author = Author.objects.get(name="J.K. Rowling")
print(author.email)
```

#### 조건부 필터링:
```python
books = Book.objects.filter(author__name="J.K. Rowling")
for book in books:
    print(book.title)
```

#### 정렬:
```python
books = Book.objects.order_by('-publication_date')  # 최신순
```

---

### 5. 데이터 수정
#### 예제:
```python
author = Author.objects.get(name="J.K. Rowling")
author.email = "newemail@example.com"
author.save()  # 변경사항 저장
```

---

### 6. 데이터 삭제
#### 예제:
```python
book = Book.objects.get(title="Harry Potter")
book.delete()
```

---

### 7. 관계 데이터 접근
`ForeignKey`를 사용하여 관련 데이터에 쉽게 접근할 수 있습니다.

#### 역참조:
```python
author = Author.objects.get(name="J.K. Rowling")
books = author.book_set.all()  # Author의 모든 Book 가져오기
```

---

### 8. 관리자 페이지 통합
Django의 관리 페이지에 모델을 등록하면, 데이터를 웹 인터페이스에서 관리할 수 있습니다.

#### `admin.py` 파일:
```python
from django.contrib import admin
from .models import Author, Book

admin.site.register(Author)
admin.site.register(Book)
```

---

### 참고 자료
- [[Django 공식 문서: 모델](https://docs.djangoproject.com/en/stable/topics/db/models/)](https://docs.djangoproject.com/en/stable/topics/db/models/)
- [[Django 공식 문서: 쿼리셋 API](https://docs.djangoproject.com/en/stable/ref/models/querysets/)](https://docs.djangoproject.com/en/stable/ref/models/querysets/)