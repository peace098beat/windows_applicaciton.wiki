```cs
using System;
using System.Collections.Generic;
using System.Data.Linq;
using System.Data.SQLite;
using System.Linq;

namespace FitBitvsMouseLogApp.DBModel
{
    public class FiSQLiteLinq
    {
        public string db_path = "";

        /// <summary>
        /// コンストラクタ
        /// </summary>
        /// <param name="db_path"></param>
        public FiSQLiteLinq(string db_path)
        {
            this.db_path = db_path;
        }

        /// <summary>
        /// Insert
        /// </summary>
        /// <param name="mList"></param>
        public void Insert(List<TTestData> mList)
        {
            // DBに接続
            SQLiteConnectionStringBuilder aConnectionString = new SQLiteConnectionStringBuilder
            {
                DataSource = this.db_path
            };

            using (SQLiteConnection aConnection = new SQLiteConnection(aConnectionString.ToString()))
            {
                aConnection.Open();

                // ここにデータベース処理コードを書く
                using (DataContext aConText = new DataContext(aConnection))
                {
                    Table<TTestData> aTableTest = aConText.GetTable<TTestData>();
                    // 以下処理
                    // ********************************************************** //
                    foreach (var item in mList)
                    {
                        aTableTest.InsertOnSubmit(item);
                    }
                    aConText.SubmitChanges();
                }
                aConnection.Close();
            }

        } // End Insert.. 

        /// <summary>
        /// 検索(SELECT)
        /// </summary>
        /// <param name="StartDt"></param>
        /// <param name="EndDt"></param>

        public List<TTestData> Search(DateTime StartDt, DateTime EndDt)
        {
            List<TTestData> Results = new List<TTestData>();

            // DBに接続
            SQLiteConnectionStringBuilder aConnectionString = new SQLiteConnectionStringBuilder
            {
                DataSource = this.db_path
            };

            using (SQLiteConnection aConnection = new SQLiteConnection(aConnectionString.ToString()))
            {
                // Start
                aConnection.Open();

                // ここにデータベース処理コードを書く
                using (DataContext aConText = new DataContext(aConnection))
                {
                    Table<TTestData> aTableTest = aConText.GetTable<TTestData>();

                    // 以下処理
                    // ********************************************************** //

                    IQueryable<TTestData> aQueryResult = aTableTest.Where(x => StartDt <= x.datetime).Where(x => x.datetime < EndDt);

                    foreach (TTestData aData in aQueryResult)
                    {
                        Results.Add(aData);
                    }

                }

                // Close
                aConnection.Close();
            }

            return Results;
        }

        /// <summary>
        /// 
        /// </summary>
        /// <returns></returns>
        public void DeleteAll()
        {

            // DBに接続
            SQLiteConnectionStringBuilder aConnectionString = new SQLiteConnectionStringBuilder
            {
                DataSource = this.db_path
            };

            using (SQLiteConnection aConnection = new SQLiteConnection(aConnectionString.ToString()))
            {
                // Start
                aConnection.Open();

                // ここにデータベース処理コードを書く
                using (DataContext aConText = new DataContext(aConnection))
                {
                    Table<TTestData> aTableTest = aConText.GetTable<TTestData>();
                    // 以下処理
                    // ********************************************************** //
                    IQueryable<TTestData> querys = from x in aTableTest select x;

                    foreach (var q in querys)
                    {
                        aTableTest.DeleteOnSubmit(q);
                    }
                    aConText.SubmitChanges();
                }

                // Close
                aConnection.Close();
            }

        } // End Delte..


        /// <summary>
        /// 
        /// </summary>
        /// <returns></returns>
        public int Count()
        {

            int count = -1;

            // DBに接続
            SQLiteConnectionStringBuilder aConnectionString = new SQLiteConnectionStringBuilder
            {
                DataSource = this.db_path
            };

            using (SQLiteConnection aConnection = new SQLiteConnection(aConnectionString.ToString()))
            {
                // Start
                aConnection.Open();

                // ここにデータベース処理コードを書く
                using (DataContext aConText = new DataContext(aConnection))
                {
                    Table<TTestData> aTableTest = aConText.GetTable<TTestData>();
                    // 以下処理
                    // ********************************************************** //
                    // 以下処理
                    count = (from x in aTableTest select x).Count();
                }

                // Close
                aConnection.Close();
            }

            return count;
        }
    }
}

```


```cs
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using FitBitvsMouseLogApp;
using System.Data.SQLite;
using FitBitvsMouseLogApp;
using System.Collections.Generic;
using FitBitvsMouseLogApp.Fitbit;
using FitBitvsMouseLogApp.DBModel;

namespace UnitTestProject1
{
    [TestClass]
    public class UnitTestSQlite
    {
        public string db_name = @"E:\WindowsAppl\FitBitvsMouseLogApp\FitBitvsMouseLogApp\fitbit.db";


        // *********************************************************************************** //


        [TestMethod]
        public void Insert_正常系_テーブルの数が3なら成功()
        {
            // 準備
            var sqlite = new FiSQLiteLinq(db_name); // DB接続
            sqlite.DeleteAll(); // 全部削除

            // Insert Data 
            int N = 10;
            List<TTestData> mlist = new List<TTestData>();
            for (int i = 0; i < N; i++)
            {
                TTestData d = new TTestData { datetime = DateTime.Parse("2017/04/01").AddDays(i).Date, heat = i * i };
                mlist.Add(d);
            }

            // Insert
            sqlite.Insert(mlist);
        }

        // *********************************************************************************** //

        [TestMethod]
        public void DelteAll_正常系_削除後カウント0()
        {
            // 準備
            var sqlite = new FiSQLiteLinq(db_name); // DB接続
            sqlite.DeleteAll(); // 全部削除

            // カウント
            int count = sqlite.Count();
            Assert.AreEqual(count, 0);
        }

        // *********************************************************************************** //

        [TestMethod]
        public void Select_正常系()
        {
            // 準備
            var sqlite = new FiSQLiteLinq(db_name); // DB接続
            sqlite.DeleteAll(); // 全部削除

            // -- Insert Data 
            int N = 10;

            List<TTestData> mlist = new List<TTestData>();
            for (int i = 0; i < N; i++)
            {
                TTestData d = new TTestData { datetime = DateTime.Parse("2017/04/01").AddDays(i).AddMinutes(3), heat = i * i };
                mlist.Add(d);
            }
            // Insert
            sqlite.Insert(mlist);


            // カウント
            List<TTestData> Querys = sqlite.Search(DateTime.Parse("2017/04/05"), DateTime.Parse("2017/04/7"));
            Assert.AreEqual(Querys.Count, 2);

            // カウントテスト
            List<TTestData> Querys2 = sqlite.Search(DateTime.Parse("2017/04/01 00:02:00"), DateTime.Parse("2017/04/01 00:04:00"));
            Assert.AreEqual(Querys2.Count, 1);

        }

        // *********************************************************************************** //




    }
}

```
