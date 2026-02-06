## 🔍 왜 SEO가 필요했을까?

"우리 모두 다빈치"라고 검색했을 때 우리 서비스가 안 나온다면?

사용자 입장에서는 "이거 진짜 서비스 맞아?" 하는 의구심이 들 수 있습니다. 검색 결과에 노출되는 것만으로도 서비스 신뢰도가 크게 높아지고, 외부에서 보기에 훨씬 완성도 있는 서비스로 인식됩니다.

또한 검색엔진 색인은 반영까지 시간이 걸리는 작업이기 때문에, 가능한 한 **초기에 설정해두는 것이 유리**합니다.

그래서 서비스 출시 전에 구글, 네이버, Bing 세 가지 주요 검색엔진에 사이트를 등록하고 SEO 최적화 작업을 진행했습니다.

<br />

## 🛠️ 무엇을 했나?

### 1. 검색엔진 등록 - 도메인 소유권 인증

**Google Search Console**

DNS 레코드를 통해 도메인 소유권을 확인했습니다. HTML meta 태그나 파일을 코드에 추가할 필요 없이 DNS 레코드 추가만으로 간단하게 인증이 완료됐습니다.

**Naver Search Advisor**

네이버는 HTML 파일을 `public` 경로에 추가하는 방식으로 진행했습니다. 권장 방식인 HTML 파일 업로드를 선택했고, main 브랜치 배포 후 소유권 확인을 완료할 예정입니다.

**Bing Webmaster Tools**

Bing은 구글 서치콘솔 계정을 연동하면 별도 인증 없이 바로 등록이 가능했습니다. 구글에서 이미 인증한 사이트 정보를 그대로 가져올 수 있어서 편했습니다.

<br />

### 2. sitemap.xml & robots.txt 설정

검색엔진이 우리 사이트 구조를 제대로 이해할 수 있도록 사이트맵과 robots.txt를 설정했습니다.

**sitemap.xml**

SPA 구조에서는 내부 라우팅으로 인해 검색엔진이 모든 페이지를 자동으로 발견하지 못할 수 있습니다. 그래서 검색엔진에 노출하고 싶은 페이지 목록을 명시적으로 제공했습니다.

중요한 건, **검색 대상이 아닌 페이지는 제외**해야 한다는 점입니다. 실시간 게임 플레이 페이지처럼 상태 변화가 잦거나 검색 노출이 불필요한 페이지는 사이트맵에 포함하지 않았습니다.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://wlldv.art/</loc>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://wlldv.art/games</loc>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

**robots.txt**

검색엔진 크롤러의 접근 범위를 정의하고, 사이트맵 위치를 안내했습니다.
```
User-agent: *
Allow: /

Sitemap: https://wlldv.art/sitemap.xml
```

<br />

### 3. 메타 태그 & OG 태그 최적화

검색 결과와 SNS 공유 시 보여지는 정보를 개선하기 위해 메타 태그를 최적화했습니다.

**기본 메타 태그**
```html
<meta name="description" content="다빈치 게임 플랫폼 설명" />
<meta name="keywords" content="다빈치, 게임, ..." />
```

**OG(Open Graph) 태그**

카카오톡, 페이스북 등에 링크를 공유했을 때 이쁘게 보이도록 OG 태그를 추가했습니다.
```html
<meta property="og:title" content="다빈치" />
<meta property="og:description" content="..." />
<meta property="og:image" content="썸네일 이미지 URL" />
<meta property="og:url" content="https://wlldv.art" />
```

<br />

### 4. H1 태그 관리

SEO에서 중요한 원칙 중 하나는 **페이지당 H1 태그는 하나만** 사용하는 것입니다.

H1은 페이지의 주제를 나타내는 가장 중요한 제목이기 때문에, 검색엔진이 페이지 내용을 이해하는 데 핵심적인 역할을 합니다. 여러 개를 사용하면 검색엔진이 페이지 주제를 명확하게 파악하기 어려워집니다.

각 페이지마다 H1 태그를 점검하고, 페이지 주제를 명확하게 표현하도록 수정했습니다.

<br />

## 결과

이제 "우리 모두 다빈치"를 구글 검색하면 우리 서비스가 1위로 검색 결과에 노출됩니다.

<img width="888" alt="image" src="https://github.com/user-attachments/assets/56a2428e-66f1-4756-858b-f06238fad2cf" />



앞으로는 Google Search Console, Naver Search Advisor 등의 도구를 통해 **어떤 검색어로 유입되는지, 클릭률은 어떤지** 등의 데이터를 분석할 수 있습니다. 이를 기반으로 지속적인 SEO 개선을 진행할 예정입니다.

초기에 설정해둔 검색엔진 등록과 SEO 최적화 덕분에, 서비스 신뢰도를 높이고 새로운 유입 경로를 확보할 수 있게 됐습니다