# 参加取消・通知整合性試験 v0.1
2026-12-20

目的：既存outbox試験で未実装だった取消操作を検証する。既存の承認バージョン方式を踏襲する。

事実：SQLiteのAFTER UPDATEトリガーは条件に合う行の更新時に動作する。CloudflareはローカルD1マイグレーションを提供する。確認日2026-12-20。
- https://www.sqlite.org/lang_createtrigger.html
- https://developers.cloudflare.com/d1/best-practices/local-development/

仮説：募集OPEN中の承認済み参加者本人による取消を許可し、開催確定後は別の取消フローを必要とする。これは暫定仕様であり、確定後の取消を永久に禁止するものではない。

実測：Python標準sqlite3のメモリDBで以下5件合格。D1/Wranglerは未実行（実行環境にWranglerなし）。並行処理・承認との統合・実配信・確定後の取消は未検証。

再現コード（Python 3）：
```python
import sqlite3
c=sqlite3.connect(':memory:')
c.executescript("""
CREATE TABLE events(id INTEGER PRIMARY KEY,host INTEGER,status TEXT,capacity INTEGER);
CREATE TABLE applications(event_id INTEGER,user_id INTEGER,status TEXT,version INTEGER DEFAULT 0,PRIMARY KEY(event_id,user_id));
CREATE TABLE outbox(event_id INTEGER,user_id INTEGER,version INTEGER,kind TEXT,PRIMARY KEY(event_id,user_id,version));
CREATE TRIGGER notify AFTER UPDATE OF status ON applications
WHEN OLD.status='APPROVED' AND NEW.status='CANCELLED'
BEGIN INSERT INTO outbox VALUES(NEW.event_id,NEW.user_id,NEW.version,'CANCELLED'); END;
INSERT INTO events VALUES(1,10,'OPEN',2);
INSERT INTO applications VALUES(1,11,'APPROVED',1);
""")
s="""UPDATE applications SET status='CANCELLED',version=version+1
WHERE event_id=? AND user_id=? AND user_id=? AND status='APPROVED'
AND EXISTS(SELECT 1 FROM events e WHERE e.id=applications.event_id AND e.status='OPEN')"""
def cancel(actor): return c.execute(s,(1,11,actor)).rowcount
assert cancel(12)==0; print('PASS unauthorized')
assert cancel(11)==1; print('PASS cancel')
assert cancel(11)==0; print('PASS retry')
assert c.execute('SELECT * FROM outbox').fetchall()==[(1,11,2,'CANCELLED')]; print('PASS notification')
c.execute("UPDATE applications SET status='APPROVED'")
c.execute("UPDATE events SET status='CONFIRMED'")
assert cancel(11)==0; print('PASS confirmed policy')
```

既存承認試験のoutbox CHECK制約はAPPROVED専用のため、統合時にはCANCELLEDも許容するマイグレーションが必要。上記は独立試験であり本番スキーマではない。actorは将来サーバー認証から取得する。次は承認・取消・開催確定の並行試験とD1ローカル移植。支出・外部連絡・実利用者データなし。経営判断不要。