### 에러 메시지

Emitted 'error' event on NodeWatcher instance at:
    at NodeWatcher.checkedEmitError (/Users/kaminion/Desktop/proj/poolim/node_modules/sane/src/node_watcher.js:143:12)
    at FSWatcher.emit (events.js:314:20)
    at FSEvent.FSWatcher._handle.onchange (internal/fs/watchers.js:184:12) {
  errno: -24,
  syscall: 'watch',
  code: 'EMFILE',
  filename: null
}

### 해결 방법

iOS에서 발생한 에러이므로 

brew update

brew install watchman

와치맨을 설치해주면 실행이 된다.
혹시 모르니 node는 stable 버전을 설치해주도록 한다.