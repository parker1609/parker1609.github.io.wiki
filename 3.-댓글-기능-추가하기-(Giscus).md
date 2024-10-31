Hugo는 댓글 기능을 위해 기본적으로 [Disqus](https://disqus.com/) 템플릿을 제공하여 간단하게 추가할 수 있다. ([설정 방법 링크](https://gohugo.io/templates/internal/#disqus))

하지만 Disqus는 다음과 같은 몇 가지 불편한 점이 있어서 다른 도구를 찾아보았다.
- Disqus 계정을 따로 만들어야 한다.
- 댓글 데이터가 Disqus 내에 저장된다.

다른 댓글 도구가 무엇인지 찾아보았을 때, 이 [링크](https://johngrib.github.io/wiki/blog/this/comment/)에 잘 정리되어 있어서 여기를 참고 했다.
이 글을 보았을 때, 오픈소스로 무료로 사용할 수 있고, github 계정만 필요하며 댓글 데이터도 github 내에 저장되는 도구가
[Giscus](https://giscus.app/ko)였다.
Giscus에도 장점을 다음과 같이 소개하고 있다.

![Giscus-장점](https://user-images.githubusercontent.com/34755287/219935997-de425231-90e0-4c47-a014-91dab47df7cb.png)

그리고 <https://giscus.app/ko> 이 링크에서 설정을 쉽게 확인하고 추가할 수 있다. 
이러한 여러 장점이 느껴져서 Giscus를 선택했다. Giscus 추가 과정은 다음과 같다.

### 1) Giscus 앱을 호스팅하는 블로그 리포지토리 {github username}.github.io에 설치를 해야 한다.
<https://github.com/apps/giscus> 이 링크에 접속하여 블로그 호스팅 리포지토리에 설치하자.

![Giscus-앱-설치](https://user-images.githubusercontent.com/34755287/219936189-9409d86c-ef37-4880-a030-9773f57af709.png)

사실 위 리포지토리를 잘못 설정했었는데, settings > Applications 로 가면 설정을 변경할 수 있다.

### 2) giscus를 설치한 리포지토리의 Discussions 설정을 on 해야 한다.
리포지토리를 생성하면, Discussions 설정은 기본적으로 off되어있다. 
이를 활성화하려면 {github username}.github.io 리포지토리 > Settings > General > Features로 이동하면
Discussions 체크박스를 볼 수 있다. 이를 클릭하여 활성화하자.

### 3) Giscus 설정 만들기
<https://giscus.app/ko> 이 링크에서 웹으로 내가 원하는 giscus 설정을 만들 수 있다.

![Giscus-설정](https://user-images.githubusercontent.com/34755287/219936445-b00a53b9-9065-4d51-aeeb-26d4963b00c3.png)

위 설정을 순서대로 진행하면 마지막에 아래와 같이 설정한 결과를 보여준다.

```html
<script src="https://giscus.app/client.js"
        data-repo="parker1609/parker1609.github.io"
        data-repo-id="R_kgDOI_VMsw"
        data-category="Announcements"
        data-category-id="DIC_kwDOI_VMs84CUTZR"
        data-mapping="og:title"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="top"
        data-theme="preferred_color_scheme"
        data-lang="ko"
        data-loading="lazy"
        crossorigin="anonymous"
        async>
</script>
```
- Discussion 제목이 페이지 og:title을 포함
- '엄격한 제목 일치 사용' 활성화
- Discussion 카테고리: Announcements
- '이 카테고리에서만 Discussion 찾기' 활성화
- 기능
  - 메인 포스트에 반응 남기기
  - 댓글 느리게 불러오기
- 테마: preferred_color_scheme

### 4) 블로그 설정에 Giscus 추가하기
3번 과정에서 만든 `<script>` 태그 결과를 글마다 추가하기 위해 Hugo에서 제공해주는 템플릿 파일로 분리하는 방법을 사용한다.
그리고 파라미터 설정값은 config.toml에서 가져오도록 분리를 해볼 예정이다.

먼저, `<script>` 태그 결과를 config.toml에 값을 가져오도록 변수를 사용하고, layouts 디렉토리안에 만들어보자.
_layouts/posts/giscus.html_ 파일을 만들어 다음 내용을 추가한다.

> 아래 코드는 이 [링크](https://cdwilson.dev/articles/using-giscus-for-comments-in-hugo/)를 참고했다.

```html
{{- if isset .Site.Params "giscus" -}}
{{- if and (isset .Site.Params.giscus "repo") (not (eq .Site.Params.giscus.repo "" )) (eq (.Params.disable_comments | default false) false) -}}
<div id="giscus_thread">
    <script src="https://giscus.app/client.js"
            data-repo="{{ .Site.Params.giscus.repo }}"
            data-repo-id="{{ .Site.Params.giscus.repoID }}"
            data-category="{{ .Site.Params.giscus.category }}"
            data-category-id="{{ .Site.Params.giscus.categoryID }}"
            data-mapping="{{ default "pathname" .Site.Params.giscus.mapping }}"
            data-strict="{{ default "0" .Site.Params.giscus.dataStrict }}"
            data-reactions-enabled="{{ default "1" .Site.Params.giscus.reactionsEnabled }}"
            data-emit-metadata="{{ default "0" .Site.Params.giscus.emitMetadata }}"
            data-input-position="{{ default "bottom" .Site.Params.giscus.inputPosition }}"
            data-theme="{{ default "light" .Site.Params.giscus.theme }}"
            data-lang="{{ default "en" .Site.Params.giscus.lang }}"
            data-loading="{{ default "lazy" .Site.Params.giscus.loading }}"
            crossorigin="anonymous"
            async>
    </script>
</div>
{{- end -}}
{{- end -}}
```
- config.toml에 gitcus 설정이 있는 경우에만 아래 태그를 추가하도록한 모습이다.
- 나머지는 모두 config.toml에 있는 값을 가져오도록 변수로 선언하였다.

config.toml 파일에 3번 과정에서 만든 설정 값을 추가해보자.

```toml
[params.giscus]
repo = "parker1609/parker1609.github.io"
repoID = "R_kgDOI_VMsw"
category = "Announcements"
categoryID = "DIC_kwDOI_VMs84CUTZR"
mapping = "og:title"
dataStrict = "1"
reactionsEnabled = "1"
emitMetadata = "0"
inputPosition = "bottom"
theme = "preferred_color_scheme"
lang = "ko"
loading = "lazy"
```

마지막으로, 글마다 Giscus가 추가되도록 _layouts/partials/comments.html_ 파일에 다음 내용을 추가하자.

```html
{{ template "posts/giscus.html" . }}
```

그리고, 글마다 있는 최상단 설정에 `comments: true` 설정도 추가되어 있어야 한다.
