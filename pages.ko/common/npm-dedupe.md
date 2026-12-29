# npm dedupe

> `node_modules` 디렉토리에서 중복을 줄입니다.
> 더 많은 정보: <https://docs.npmjs.com/cli/npm-dedupe/>.

- `node_modules`의 패키지 중복 제거:

`npm {{[ddp|dedupe]}}`

- 중복 제거 시 선택적/피어 의존성 건너뛰기:

`npm {{[ddp|dedupe]}} --omit {{optional|peer}}`

- 문제 해결을 위한 자세한 로깅 활성화:

`npm {{[ddp|dedupe]}} --loglevel verbose`
