# GitHub Branch 보호 규칙 안내
<h2><strong>대상 브랜치</strong></h2>
<ul>
<li>main 브랜치</li>
</ul>
<h2><strong>보호 규칙 요약</strong></h2>

브랜치 | 보호 규칙 | 설명
-- | -- | --
main | 삭제 금지 | 브랜치 삭제 방지 (git push origin :main 등 금지)
main | 강제 푸시 금지 | force push (git push --force) 차단
main | PR 병합 필수 | 모든 변경 사항은 반드시 Pull Request를 통해 병합해야 함. 직접 push는 금지됨


<h2><strong>Pull Request 병합 조건</strong></h2>
<ul>
<li>PR 1건 이상의 리뷰 승인 필수</li>
<li>PR 내 코드 리뷰 코멘트는 전부 해결되어야 병합이 가능</li>
<li>Merge 방식은 Merge, Squash, Rebase 모두 허용</li>
</ul>
<h2><strong>기타 사항</strong></h2>
<ul>
<li>새 커밋을 푸시해도 기존 리뷰는 유지</li>
<li>마지막 커밋 작성자의 승인 여부는 고려 X</li>
<li>현재 Copilot 자동 리뷰 기능 작동 X</li>
</ul>
<h2><strong>우회 권한</strong></h2>
<ul>
<li>관리자를 포함한 누구도 우회 불과(이후 설정 가능)</li>
</ul>
<h2><strong>적용 이유</strong></h2>
<ul>
<li>실수로 인한 브랜치 삭제 및 force push 방지 (main에 한해서)</li>
<li>코드 리뷰 기반으로 안전한 병합 흐름</li>
<li>병합 전 피드백 해결을 강제함으로써 안정성 확보</li>
</ul>
<hr>
<p>필요 시 dev, release/* 등 추가 브랜치에도 동일한 정책을 적용 가능</p>
<p>질문이나 예외 요청은 클라우드 엔지니어에게 문의</p>
<!-- notionvc: 1e35cb75-3101-493d-8a1e-7eb7f1d63f66 -->