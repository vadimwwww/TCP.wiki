
`// SocketServer.cs
using System;
using System.Text;
using System.Net;
using System.Net.Sockets;
using System.Collections.Generic;
using Newtonsoft.Json;
using SocketServer;
using NUnit.Framework;
using System.IO;

namespace SocketServer
{

	public interface IObserver
	{
		void Update(Object ob);
	}

	public interface IObservable
	{
       
		void RegisterObserver(IObserver o);
		void RemoveObserver(IObserver o);
		void NotifyObservers();
	}
  
	public class Stock : IObservable
	{
		public StockInfo SInfo { protected set; get; } // информация

		List<IObserver> observers;

		public Stock()
		{
			observers = new List<IObserver>();
			SInfo = new StockInfo();
		}
        [Test]
        public void RegisterObserver(IObserver o)
		{
			observers.Add(o);
		}
        [Test]
        public void RemoveObserver(IObserver o)
		{
			observers.Remove(o);
		}
        [Test]
        public void NotifyObservers()
		{
			foreach (IObserver o in observers)
			{
				o.Update(SInfo);
			}
		}
        [Test]
        public void inform()
		{
			Random rnd = new Random();
			SInfo.Tok = rnd.Next(20, 40);
			SInfo.Voltage = rnd.Next(30, 50);
			NotifyObservers();
		}
        [Test]
        public void inform(StockInfo info)
		{
			Random rnd = new Random();
			SInfo.Tok = info.Tok;
			SInfo.Voltage = info.Voltage;
			NotifyObservers();
		}
	}
  
	public class StockInfo
	{
		public int Tok { get; set; }
		public int Voltage { get; set; }
	}
   
	public class Tok : IObserver
	{
		public string Name { get; set; }
		IObservable stock;

		public Tok(string name, IObservable obs)
		{
			this.Name = name;
			stock = obs;
			stock.RegisterObserver(this);
		}
        [Test]
        public void Update(object ob)
		{
			StockInfo sInfo = (StockInfo) ob;

			Console.WriteLine("Ток : {1}", this.Name, sInfo.Tok);
		}
        [Test]
        public void Stop()
		{
			stock.RemoveObserver(this);
			stock = null;
		}
	}

	public class Voltage : IObserver
	{
		public string Name { get; set; }
		IObservable stock;

		public Voltage(string name, IObservable obs)
		{
			this.Name = name;
			stock = obs;
			stock.RegisterObserver(this);
		}
        [Test]
        public void Update(object ob)
		{
			StockInfo sInfo = (StockInfo) ob;


			Console.WriteLine("Напряжение {1}", this.Name, sInfo.Voltage);
		}
	}

	public class Client : IObserver, IDisposable
	{
		Socket handler;
		IObservable stock;
        filess file;
		public Client(Socket handler, IObservable obs)
		{
			this.handler = handler;
			stock = obs;
			stock.RegisterObserver(this);
		}
        [Test]
        public void Update(object ob)
		{
			if (!handler.Connected)
			{
				// Сокет недействительный, удаляем клиента
				Dispose();
				return;
			}

			// Отправляем ответ клиенту
			var info = (StockInfo)ob;
			string reply = JsonConvert.SerializeObject(info);
			byte[] msg = Encoding.UTF8.GetBytes(reply);
			handler.Send(msg);
		}
        [Test]
        public void Dispose()
		{
			stock.RemoveObserver(this);
			handler.Shutdown(SocketShutdown.Both);
			handler.Close();
		}
	}

     public class filess
    {
            using (var writer = new StreamWriter("program.cfg"))
                {
                    writer.WriteLine(ipEndPoint.Address.ToString());
                    writer.WriteLine(ipEndPoint.Port);
                }
    }
}

class Program
{
        
    static void Main(string[] args)
	{
		Stock stock = new Stock();
		Tok tok = new Tok("Ток", stock);
        Voltage Voltage = new Voltage("Напряжение", stock);

		// имитация торгов

		stock.inform();

		// Устанавливаем для сокета локальную конечную точку
		IPHostEntry ipHost = Dns.GetHostEntry("localhost");
		IPAddress ipAddr = ipHost.AddressList[0];
		IPEndPoint ipEndPoint = new IPEndPoint(ipAddr, 11000);

		// Создаем сокет Tcp/Ip
		Socket sListener = new Socket(ipAddr.AddressFamily, SocketType.Stream, ProtocolType.Tcp);



		// Назначаем сокет локальной конечной точке и слушаем входящие сокеты
		try
		{
			sListener.Bind(ipEndPoint);
			sListener.Listen(10);

			// Начинаем слушать соединения
			while (true)
			{
				Console.WriteLine("Ожидаем соединение через порт {0}", ipEndPoint);

				// Программа приостанавливается, ожидая входящее соединение
				Socket handler = sListener.Accept();

				//var client = new Client(handler, stock);

				var info = stock.SInfo;
				string reply = JsonConvert.SerializeObject(info);
				byte[] msg = Encoding.UTF8.GetBytes(reply);
				handler.Send(msg);
            
                string data = null;

				// Мы дождались клиента, пытающегося с нами соединиться

				byte[] bytes = new byte[1024];
				int bytesRec = handler.Receive(bytes);

				data += Encoding.UTF8.GetString(bytes, 0, bytesRec);

				info = JsonConvert.DeserializeObject<StockInfo>(data);

				// Производим торги
				stock.inform(info);

				reply = JsonConvert.SerializeObject(info);
				msg = Encoding.UTF8.GetBytes(reply);
				handler.Send(msg);

				// Показываем данные на консоли
				Console.Write("Полученный текст: " + data + "\n\n");
			}
		}
		catch (Exception ex)
		{
			Console.WriteLine(ex.ToString());
		}
		finally
		{
			tok.Stop();
			//sListener.Shutdown(SocketShutdown.Both);
			//sListener.Close();
			Console.ReadLine();
		}
	}
}
`