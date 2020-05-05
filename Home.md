# DirectX12を勉強する！
DirectX12をGW中に勉強するためのリポジトリ...

# ウィンドウを表示する！
## WinMain関数
Windowsプログラムの主要なインクルードファイルは「windows.h」
Windowsプログラムにはmain関数がなく、WinMain関数がエントリポイントになる。

以下がWinMainの関数定義
`int WINAPI WinMain(HINSTANCE hInstance, HINSTNCE hPrevInstance, LPSTR lpCmdLine, int nCmdSHow);`

WINAPIは「windows.h」に定義されていている
`#define WINAPI __stdcall`
__stdcallはWin32API関数を呼び出すときの規約

LRESULTはWindows APIで用いられる変数型の1つ
API関数の返却値としてよく使われており、Win32環境では32ビット長、Win64環境では64ビット長である

## IID_PPV_ARGSマクロ
インターフェイス識別子（IID）を取得することができる
インターフェイス識別子とインターフェイスポインタが一致しないというコーディングエラー勉強する！
DirectX12をGW中に勉強するためのリポジトリ...

# ウィンドウを表示する！
## WinMain関数
Windowsプログラムの主要なインクルードファイルは「windows.h」
Windowsプログラムにはmain関数がなく、WinMain関数がエントリポイントになる。

以下がWinMainの関数定義
`int WINAPI WinMain(HINSTANCE hInstance, HINSTNCE hPrevInstance, LPSTR lpCmdLine, int nCmdSHow);`

WINAPIは「windows.h」に定義されていている
`#define WINAPI __stdcall`
__stdcallはWin32API関数を呼び出すときの規約

LRESULTはWindows APIで用いられる変数型の1つ
API関数の返却値としてよく使われており、Win32環境では32ビット長、Win64環境では64ビット長である

## IID_PPV_ARGSマクロ
インターフェイス識別子（IID）を取得することができる
インターフェイス識別子とインターフェイスポインタが一致しないというコーディングエラーを防ぐことができるので便利

# 初期化
## DebugLayer
DirectX12のデバッグを行うための機能
## DXGI Factory
DirectX Graphics Infrastructureのこと
※CreateDXGIFactory,CreateDXGIFactory1,CreateDXGIFactory2などの違いは生成するDXGI Factoryのバージョンが異なる
## WARP
Windows Advanced Rasterization Platformというソフトデバイスのこと
DirectXのハードウェア処理の部分をソフトウェアで行ってくれる