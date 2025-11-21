# 実践課題2: リアクティブフォーム検証

## 目次

1. [学習目標](#学習目標)
2. [要件定義](#要件定義)
3. [実装ガイド](#実装ガイド)
4. [完成コード](#完成コード)
5. [発展課題](#発展課題)

---

## 学習目標

この課題を通じて以下を習得します:

- `combineLatest` - 複数の入力の結合
- `BehaviorSubject` - 状態管理
- `map` - バリデーションロジック
- リアクティブな状態管理パターン

**実務での応用**: 登録フォーム、設定画面、複雑な入力フォーム

---

## 要件定義

### 機能要件

**ユーザー登録フォーム**

1. **入力フィールド**
   - ユーザー名（3文字以上、英数字のみ）
   - メールアドレス（有効な形式）
   - パスワード（8文字以上、大小英字+数字）
   - パスワード確認（パスワードと一致）

2. **バリデーション**
   - リアルタイムエラー表示
   - すべて有効な場合のみ送信ボタンを有効化
   - 入力中はリアルタイムで検証状態を更新

3. **UX 機能**
   - パスワード強度表示
   - バリデーション状態のビジュアル化
   - フォーム全体の有効性表示

---

## 実装ガイド

### Step 1: HTML構造

`index.html`:

```html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>リアクティブフォーム検証</title>
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        min-height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 20px;
      }

      .container {
        background: white;
        border-radius: 12px;
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        max-width: 500px;
        width: 100%;
        padding: 40px;
      }

      h1 {
        margin-bottom: 30px;
        color: #333;
        text-align: center;
      }

      .form-group {
        margin-bottom: 25px;
      }

      label {
        display: block;
        margin-bottom: 8px;
        color: #555;
        font-weight: 500;
        font-size: 14px;
      }

      input {
        width: 100%;
        padding: 12px 16px;
        font-size: 16px;
        border: 2px solid #ddd;
        border-radius: 6px;
        outline: none;
        transition: all 0.3s;
      }

      input:focus {
        border-color: #667eea;
      }

      input.valid {
        border-color: #48bb78;
        background-color: #f0fff4;
      }

      input.invalid {
        border-color: #f56565;
        background-color: #fff5f5;
      }

      .error {
        color: #f56565;
        font-size: 13px;
        margin-top: 6px;
        min-height: 20px;
      }

      .password-strength {
        margin-top: 8px;
      }

      .strength-bar {
        height: 4px;
        background: #e2e8f0;
        border-radius: 2px;
        overflow: hidden;
        margin-bottom: 6px;
      }

      .strength-fill {
        height: 100%;
        transition: all 0.3s;
        width: 0%;
      }

      .strength-weak {
        width: 33%;
        background: #f56565;
      }

      .strength-medium {
        width: 66%;
        background: #ed8936;
      }

      .strength-strong {
        width: 100%;
        background: #48bb78;
      }

      .strength-text {
        font-size: 12px;
        color: #718096;
      }

      .form-status {
        margin-bottom: 20px;
        padding: 15px;
        border-radius: 6px;
        font-size: 14px;
        text-align: center;
      }

      .form-status.valid {
        background: #c6f6d5;
        color: #22543d;
      }

      .form-status.invalid {
        background: #fed7d7;
        color: #742a2a;
      }

      button {
        width: 100%;
        padding: 14px;
        font-size: 16px;
        font-weight: 600;
        color: white;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        border: none;
        border-radius: 6px;
        cursor: pointer;
        transition: all 0.3s;
      }

      button:hover:not(:disabled) {
        transform: translateY(-2px);
        box-shadow: 0 10px 20px rgba(102, 126, 234, 0.4);
      }

      button:disabled {
        background: #cbd5e0;
        cursor: not-allowed;
        transform: none;
      }

      .debug {
        margin-top: 20px;
        padding: 15px;
        background: #f7fafc;
        border-radius: 6px;
        font-family: 'Courier New', monospace;
        font-size: 12px;
        max-height: 200px;
        overflow-y: auto;
      }

      .debug-item {
        margin-bottom: 4px;
        color: #4a5568;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>ユーザー登録</h1>

      <div id="formStatus" class="form-status"></div>

      <form id="registrationForm">
        <div class="form-group">
          <label for="username">ユーザー名</label>
          <input type="text" id="username" placeholder="例: user123" />
          <div id="usernameError" class="error"></div>
        </div>

        <div class="form-group">
          <label for="email">メールアドレス</label>
          <input type="email" id="email" placeholder="例: user@example.com" />
          <div id="emailError" class="error"></div>
        </div>

        <div class="form-group">
          <label for="password">パスワード</label>
          <input type="password" id="password" />
          <div id="passwordError" class="error"></div>
          <div class="password-strength">
            <div class="strength-bar">
              <div id="strengthFill" class="strength-fill"></div>
            </div>
            <div id="strengthText" class="strength-text"></div>
          </div>
        </div>

        <div class="form-group">
          <label for="confirmPassword">パスワード確認</label>
          <input type="password" id="confirmPassword" />
          <div id="confirmPasswordError" class="error"></div>
        </div>

        <button type="submit" id="submitBtn" disabled>登録する</button>
      </form>

      <div id="debug" class="debug"></div>
    </div>

    <script type="module" src="./main.ts"></script>
  </body>
</html>
```

### Step 2: バリデーション関数

`validators.ts`:

```typescript
// バリデーション結果の型
export interface ValidationResult {
  valid: boolean;
  error?: string;
}

// ユーザー名バリデーション
export function validateUsername(value: string): ValidationResult {
  if (!value) {
    return { valid: false, error: 'ユーザー名は必須です' };
  }
  if (value.length < 3) {
    return { valid: false, error: 'ユーザー名は3文字以上必要です' };
  }
  if (!/^[a-zA-Z0-9_]+$/.test(value)) {
    return {
      valid: false,
      error: 'ユーザー名は英数字とアンダースコアのみ使用できます',
    };
  }
  return { valid: true };
}

// メールバリデーション
export function validateEmail(value: string): ValidationResult {
  if (!value) {
    return { valid: false, error: 'メールアドレスは必須です' };
  }
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailRegex.test(value)) {
    return { valid: false, error: '有効なメールアドレスを入力してください' };
  }
  return { valid: true };
}

// パスワード強度
export type PasswordStrength = 'weak' | 'medium' | 'strong';

export interface PasswordValidationResult extends ValidationResult {
  strength?: PasswordStrength;
}

// パスワードバリデーション
export function validatePassword(value: string): PasswordValidationResult {
  if (!value) {
    return { valid: false, error: 'パスワードは必須です' };
  }
  if (value.length < 8) {
    return {
      valid: false,
      error: 'パスワードは8文字以上必要です',
      strength: 'weak',
    };
  }

  const hasLower = /[a-z]/.test(value);
  const hasUpper = /[A-Z]/.test(value);
  const hasNumber = /[0-9]/.test(value);

  let strength: PasswordStrength;
  let strengthCount = 0;
  if (hasLower) strengthCount++;
  if (hasUpper) strengthCount++;
  if (hasNumber) strengthCount++;

  if (strengthCount === 3) {
    strength = 'strong';
  } else if (strengthCount === 2) {
    strength = 'medium';
  } else {
    strength = 'weak';
  }

  if (!hasLower || !hasUpper || !hasNumber) {
    return {
      valid: false,
      error: 'パスワードは大文字、小文字、数字をすべて含む必要があります',
      strength,
    };
  }

  return { valid: true, strength };
}

// パスワード確認バリデーション
export function validateConfirmPassword(
  password: string,
  confirmPassword: string
): ValidationResult {
  if (!confirmPassword) {
    return { valid: false, error: 'パスワード確認は必須です' };
  }
  if (password !== confirmPassword) {
    return { valid: false, error: 'パスワードが一致しません' };
  }
  return { valid: true };
}
```

### Step 3: リアクティブフォーム

`main.ts`:

```typescript
import { fromEvent, BehaviorSubject, combineLatest } from 'rxjs';
import { map, debounceTime, distinctUntilChanged } from 'rxjs/operators';
import {
  validateUsername,
  validateEmail,
  validatePassword,
  validateConfirmPassword,
  ValidationResult,
  PasswordValidationResult,
} from './validators';

// DOM 要素
const form = document.getElementById('registrationForm') as HTMLFormElement;
const usernameInput = document.getElementById('username') as HTMLInputElement;
const emailInput = document.getElementById('email') as HTMLInputElement;
const passwordInput = document.getElementById('password') as HTMLInputElement;
const confirmPasswordInput = document.getElementById(
  'confirmPassword'
) as HTMLInputElement;
const submitBtn = document.getElementById('submitBtn') as HTMLButtonElement;

const usernameError = document.getElementById('usernameError')!;
const emailError = document.getElementById('emailError')!;
const passwordError = document.getElementById('passwordError')!;
const confirmPasswordError = document.getElementById('confirmPasswordError')!;
const formStatus = document.getElementById('formStatus')!;
const strengthFill = document.getElementById('strengthFill')!;
const strengthText = document.getElementById('strengthText')!;
const debugDiv = document.getElementById('debug')!;

// デバッグログ
let debugLogs: string[] = [];
function addDebugLog(message: string) {
  debugLogs.push(message);
  if (debugLogs.length > 8) debugLogs.shift();
  debugDiv.innerHTML = debugLogs
    .map((log) => `<div class="debug-item">${log}</div>`)
    .join('');
}

// フィールドごとの State
const username$ = new BehaviorSubject<string>('');
const email$ = new BehaviorSubject<string>('');
const password$ = new BehaviorSubject<string>('');
const confirmPassword$ = new BehaviorSubject<string>('');

// 入力イベントを BehaviorSubject に接続
fromEvent(usernameInput, 'input')
  .pipe(
    map((e) => (e.target as HTMLInputElement).value),
    debounceTime(300),
    distinctUntilChanged()
  )
  .subscribe(username$);

fromEvent(emailInput, 'input')
  .pipe(
    map((e) => (e.target as HTMLInputElement).value),
    debounceTime(300),
    distinctUntilChanged()
  )
  .subscribe(email$);

fromEvent(passwordInput, 'input')
  .pipe(
    map((e) => (e.target as HTMLInputElement).value),
    debounceTime(300),
    distinctUntilChanged()
  )
  .subscribe(password$);

fromEvent(confirmPasswordInput, 'input')
  .pipe(
    map((e) => (e.target as HTMLInputElement).value),
    debounceTime(300),
    distinctUntilChanged()
  )
  .subscribe(confirmPassword$);

// バリデーション結果の Observable
const usernameValidation$ = username$.pipe(
  map((value) => validateUsername(value))
);

const emailValidation$ = email$.pipe(map((value) => validateEmail(value)));

const passwordValidation$ = password$.pipe(
  map((value) => validatePassword(value))
);

const confirmPasswordValidation$ = combineLatest([
  password$,
  confirmPassword$,
]).pipe(
  map(([password, confirmPassword]) =>
    validateConfirmPassword(password, confirmPassword)
  )
);

// フォーム全体の有効性
const formValid$ = combineLatest([
  usernameValidation$,
  emailValidation$,
  passwordValidation$,
  confirmPasswordValidation$,
]).pipe(
  map(([username, email, password, confirmPassword]) => {
    return (
      username.valid && email.valid && password.valid && confirmPassword.valid
    );
  })
);

// UI 更新
usernameValidation$.subscribe((result) => {
  updateFieldUI(usernameInput, usernameError, result);
  addDebugLog(`ユーザー名: ${result.valid ? '✓' : '✗'}`);
});

emailValidation$.subscribe((result) => {
  updateFieldUI(emailInput, emailError, result);
  addDebugLog(`メール: ${result.valid ? '✓' : '✗'}`);
});

passwordValidation$.subscribe((result) => {
  updateFieldUI(passwordInput, passwordError, result);
  updatePasswordStrength(result as PasswordValidationResult);
  addDebugLog(`パスワード: ${result.valid ? '✓' : '✗'}`);
});

confirmPasswordValidation$.subscribe((result) => {
  updateFieldUI(confirmPasswordInput, confirmPasswordError, result);
  addDebugLog(`パスワード確認: ${result.valid ? '✓' : '✗'}`);
});

formValid$.subscribe((isValid) => {
  submitBtn.disabled = !isValid;
  updateFormStatus(isValid);
  addDebugLog(`フォーム全体: ${isValid ? '✓ 有効' : '✗ 無効'}`);
});

// UI 更新関数
function updateFieldUI(
  input: HTMLInputElement,
  errorDiv: HTMLElement,
  result: ValidationResult
) {
  if (input.value === '') {
    input.classList.remove('valid', 'invalid');
    errorDiv.textContent = '';
    return;
  }

  if (result.valid) {
    input.classList.remove('invalid');
    input.classList.add('valid');
    errorDiv.textContent = '';
  } else {
    input.classList.remove('valid');
    input.classList.add('invalid');
    errorDiv.textContent = result.error || '';
  }
}

function updatePasswordStrength(result: PasswordValidationResult) {
  if (!passwordInput.value) {
    strengthFill.className = 'strength-fill';
    strengthText.textContent = '';
    return;
  }

  const strength = result.strength || 'weak';
  strengthFill.className = `strength-fill strength-${strength}`;

  const strengthMessages = {
    weak: '弱い',
    medium: '普通',
    strong: '強い',
  };
  strengthText.textContent = `パスワード強度: ${strengthMessages[strength]}`;
}

function updateFormStatus(isValid: boolean) {
  if (!usernameInput.value && !emailInput.value && !passwordInput.value) {
    formStatus.textContent = '';
    formStatus.className = 'form-status';
    return;
  }

  if (isValid) {
    formStatus.textContent = '✓ すべての入力が有効です';
    formStatus.className = 'form-status valid';
  } else {
    formStatus.textContent = '入力内容を確認してください';
    formStatus.className = 'form-status invalid';
  }
}

// フォーム送信
form.addEventListener('submit', (e) => {
  e.preventDefault();

  const formData = {
    username: username$.value,
    email: email$.value,
    password: password$.value,
  };

  console.log('フォーム送信:', formData);
  addDebugLog('✓ フォーム送信成功');

  alert('登録成功！ コンソールを確認してください。');

  // フォームリセット
  form.reset();
  username$.next('');
  email$.next('');
  password$.next('');
  confirmPassword$.next('');
});

addDebugLog('フォームアプリケーション起動');
```

---

## 完成コード

上記のコードで完全に動作するリアクティブフォーム検証が完成します。

### ディレクトリ構成

```
src/projects/form-validation/
├── index.html
├── main.ts
└── validators.ts
```

---

## 発展課題

### レベル1: 機能追加

1. **非同期バリデーション**
   ```typescript
   // ユーザー名の重複チェック
   const usernameAvailable$ = username$.pipe(
     debounceTime(500),
     switchMap((username) => checkUsernameAvailability(username)),
     shareReplay(1)
   );
   ```

2. **電話番号フィールド追加**
   - 国際電話番号形式のバリデーション

3. **利用規約チェックボックス**
   - チェックされていないと送信不可

### レベル2: UX 改善

1. **フィールドごとの状態アイコン**
   - ✓ 有効、✗ 無効、⏳ 検証中

2. **送信中の状態管理**
   ```typescript
   const isSubmitting$ = new BehaviorSubject(false);

   formValid$.pipe(
     combineLatestWith(isSubmitting$),
     map(([valid, submitting]) => valid && !submitting)
   ).subscribe(canSubmit => {
     submitBtn.disabled = !canSubmit;
   });
   ```

3. **アニメーション**
   - エラーメッセージのフェードイン/アウト

### レベル3: 高度な実装

1. **カスタムバリデータシステム**
   ```typescript
   type Validator<T> = (value: T) => ValidationResult;

   function createField<T>(
     initialValue: T,
     validators: Validator<T>[]
   ) {
     const value$ = new BehaviorSubject(initialValue);
     const validation$ = value$.pipe(
       map((value) => {
         for (const validator of validators) {
           const result = validator(value);
           if (!result.valid) return result;
         }
         return { valid: true };
       })
     );
     return { value$, validation$ };
   }
   ```

2. **フォームビルダー**
   - 設定からフォームを自動生成

3. **状態の永続化**
   - LocalStorage にフォーム状態を保存
   - ページリロード時に復元

---

## 学習ポイントまとめ

### 使用した RxJS パターン

1. **BehaviorSubject** - 状態管理
2. **combineLatest** - 複数の状態の結合
3. **map** - データ変換とバリデーション
4. **debounceTime** - 入力の遅延
5. **distinctUntilChanged** - 不要な更新の削減

### 実務での応用

- **登録フォーム** - ユーザー登録、会員登録
- **設定画面** - プロフィール編集
- **多段階フォーム** - ウィザード形式の入力
- **動的フォーム** - 条件により項目が変わる

---

**次の課題:**

- [リアルタイムダッシュボード](04-realtime-dashboard.md) - WebSocket + interval
- [ドラッグ&ドロップ](05-drag-and-drop.md) - fromEvent の高度な使用

[📚 カリキュラムトップに戻る](../../README.md)
