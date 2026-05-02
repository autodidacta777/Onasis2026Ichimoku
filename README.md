//+------------------------------------------------------------------+
//| Onasis Ichimoku EA — Corregido                                   |
//+------------------------------------------------------------------+
#property strict
#property indicator_chart_window

// ===== INPUTS =====
input int Tenkan      = 9;
input int Kijun       = 26;
input int Senkou      = 52;

input double Lots        = 0.01;
input int    StopLoss    = 300;
input int    TakeProfit  = 600;
input int    Slippage    = 3;
input int    Magic       = 123456;   // FIX #4: Magic Number agregado
input int    MaxReentries = 3;

// ===== TRAILING =====
input int TrailStartPips    = 80;
input int TrailDistancePips = 40;

// ===== PANEL POS =====
int XB = 20,  YB = 20;
int XS = 260, YS = 20;

// ===== ESTADO =====
int  trend      = 0;
bool tenkanUsed = false;
int  reentries  = 0;

//+------------------------------------------------------------------+
// FIX #1 y #3: Pip() para brokers 4 y 5 dígitos
//+------------------------------------------------------------------+
double Pip()
{
   if(Digits == 3 || Digits == 5) return Point * 10;
   return Point;
}

//+------------------------------------------------------------------+
// Label helper
//+------------------------------------------------------------------+
void Txt(string name, string txt, int x, int y, color clr, int sz=10)
{
   if(ObjectFind(0, name) < 0)
      ObjectCreate(0, name, OBJ_LABEL, 0, 0, 0);

   ObjectSetText(name, txt, sz, "Arial", clr);
   ObjectSet(name, OBJPROP_CORNER,    0);
   ObjectSet(name, OBJPROP_XDISTANCE, x);
   ObjectSet(name, OBJPROP_YDISTANCE, y);
}

//+------------------------------------------------------------------+
// FIX #4: HayOrdenes filtra por Magic Number
//+------------------------------------------------------------------+
bool HayOrdenes()
{
   for(int i = 0; i < OrdersTotal(); i++)
      if(OrderSelect(i, SELECT_BY_POS, MODE_TRADES))
         if(OrderSymbol() == Symbol() && OrderMagicNumber() == Magic)
            return true;
   return false;
}

//+------------------------------------------------------------------+
// Contar órdenes activas por Magic (para panel)
//+------------------------------------------------------------------+
int ContarOrdenes()
{
   int cnt = 0;
   for(int i = 0; i < OrdersTotal(); i++)
      if(OrderSelect(i, SELECT_BY_POS, MODE_TRADES))
         if(OrderSymbol() == Symbol() && OrderMagicNumber() == Magic)
            cnt++;
   return cnt;
}

//+------------------------------------------------------------------+
// FIX #3: Trailing Stop con Pip() correcto
//+------------------------------------------------------------------+
void TrailingStop()
{
   double pip = Pip();

   for(int i = 0; i < OrdersTotal(); i++)
   {
      if(!OrderSelect(i, SELECT_BY_POS, MODE_TRADES)) continue;
      if(OrderSymbol()      != Symbol()) continue;
      if(OrderMagicNumber() != Magic)    continue;

      // BUY
      if(OrderType() == OP_BUY)
      {
         double profitPips = (Bid - OrderOpenPrice()) / pip;
         if(profitPips >= TrailStartPips)
         {
            double newSL = Bid - TrailDistancePips * pip;
            if(newSL > OrderStopLoss())
               OrderModify(OrderTicket(), OrderOpenPrice(), newSL,
                           OrderTakeProfit(), 0, clrGreen);
         }
      }

      // SELL
      if(OrderType() == OP_SELL)
      {
         double profitPips = (OrderOpenPrice() - Ask) / pip;
         if(profitPips >= TrailStartPips)
         {
            double newSL = Ask + TrailDistancePips * pip;
            if(OrderStopLoss() == 0 || newSL < OrderStopLoss())
               OrderModify(OrderTicket(), OrderOpenPrice(), newSL,
                           OrderTakeProfit(), 0, clrRed);
         }
      }
   }
}

//+------------------------------------------------------------------+
// OnInit
//+------------------------------------------------------------------+
int OnInit()
{
   return INIT_SUCCEEDED;
}

//+------------------------------------------------------------------+
// OnDeinit
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
   ObjectsDeleteAll(0, "B");
   ObjectsDeleteAll(0, "S");
}

//+------------------------------------------------------------------+
// OnTick
//+------------------------------------------------------------------+
void OnTick()
{
   double pip = Pip();

   // Trailing siempre activo
   TrailingStop();

   // ===== ICHIMOKU =====
   double tenkan_ = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_TENKANSEN,  0);
   double kijun_  = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_KIJUNSEN,   0);
   double chikou  = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_CHIKOUSPAN, Kijun);
   double precio  = Close[Kijun];
   double spanA   = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_SENKOUSPANA, 0);
   double spanB   = iIchimoku(NULL, 0, Tenkan, Kijun, Senkou, MODE_SENKOUSPANB, 0);
   double nubeSup = MathMax(spanA, spanB);
   double nubeInf = MathMin(spanA, spanB);

   // ===== CONFIRMACIONES =====
   bool BullConfirm = tenkan_ > kijun_ && chikou > precio && Close[0] > nubeSup;
   bool BearConfirm = tenkan_ < kijun_ && chikou < precio && Close[0] < nubeInf;

   bool BullTenkan = BullConfirm && Low[0]  <= tenkan_;
   bool BearTenkan = BearConfirm && High[0] >= tenkan_;

   bool BullKijun  = BullConfirm && Low[0]  <= kijun_;
   bool BearKijun  = BearConfirm && High[0] >= kijun_;

   // ===== RESET DE ESTADO =====
   if(!BullConfirm && trend ==  1) { trend = 0; tenkanUsed = false; reentries = 0; }
   if(!BearConfirm && trend == -1) { trend = 0; tenkanUsed = false; reentries = 0; }

   // ===== ENTRADA TENKAN =====
   // FIX #1: SL/TP con Pip() | FIX #4: Magic en OrderSend
   if(!HayOrdenes())
   {
      if(BullTenkan && !tenkanUsed)
      {
         double sl = Bid - StopLoss   * pip;
         double tp = Bid + TakeProfit * pip;
         int ticket = OrderSend(Symbol(), OP_BUY, Lots, Ask, Slippage,
                                sl, tp, "Bull Tenkan", Magic, 0, clrLime);
         if(ticket > 0) { trend = 1; tenkanUsed = true; }
      }

      if(BearTenkan && !tenkanUsed)
      {
         double sl = Ask + StopLoss   * pip;
         double tp = Ask - TakeProfit * pip;
         int ticket = OrderSend(Symbol(), OP_SELL, Lots, Bid, Slippage,
                                sl, tp, "Bear Tenkan", Magic, 0, clrRed);
         if(ticket > 0) { trend = -1; tenkanUsed = true; }
      }
   }

   // ===== REENTRADAS KIJUN =====
   // FIX #2: verificar !HayOrdenes() para no abrir en mismo tick
   // FIX #1: SL/TP con Pip() | FIX #4: Magic en OrderSend
   if(reentries < MaxReentries && !HayOrdenes())
   {
      if(BullKijun && trend == 1)
      {
         double sl = Bid - StopLoss   * pip;
         double tp = Bid + TakeProfit * pip;
         int ticket = OrderSend(Symbol(), OP_BUY, Lots, Ask, Slippage,
                                sl, tp, "Bull Kijun", Magic, 0, clrGreen);
         if(ticket > 0) reentries++;
      }

      if(BearKijun && trend == -1)
      {
         double sl = Ask + StopLoss   * pip;
         double tp = Ask - TakeProfit * pip;
         int ticket = OrderSend(Symbol(), OP_SELL, Lots, Bid, Slippage,
                                sl, tp, "Bear Kijun", Magic, 0, clrRed);
         if(ticket > 0) reentries++;
      }
   }

   // ===== PANEL BULL =====
   int ordenes = ContarOrdenes();
   Txt("BT", "BULLISH PANEL",         XB, YB,      clrAqua,     11);
   Txt("B1", (BullConfirm  ?"✔ ":"✘ ")+"Confirmacion",   XB, YB+25, BullConfirm  ?clrLime:clrGray);
   Txt("B2", (BullTenkan   ?"✔ ":"✘ ")+"Pullback Tenkan",XB, YB+45, BullTenkan   ?clrLime:clrGray);
   Txt("B3", (BullKijun    ?"✔ ":"✘ ")+"Reentrada Kijun",XB, YB+65, BullKijun    ?clrLime:clrGray);
   Txt("B4", "Reentradas: "+string(reentries),            XB, YB+85, clrWhite);
   Txt("B5", "Ordenes act: "+string(ordenes),             XB, YB+105,clrWhite);
   Txt("B6", "Magic: "+string(Magic),                     XB, YB+125,clrYellow);

   // ===== PANEL BEAR =====
   Txt("ST", "BEARISH PANEL",          XS, YS,      clrOrangeRed,11);
   Txt("S1", (BearConfirm  ?"✔ ":"✘ ")+"Confirmacion",   XS, YS+25, BearConfirm  ?clrRed:clrGray);
   Txt("S2", (BearTenkan   ?"✔ ":"✘ ")+"Pullback Tenkan",XS, YS+45, BearTenkan   ?clrRed:clrGray);
   Txt("S3", (BearKijun    ?"✔ ":"✘ ")+"Reentrada Kijun",XS, YS+65, BearKijun    ?clrRed:clrGray);
   Txt("S4", "Reentradas: "+string(reentries),            XS, YS+85, clrWhite);
   Txt("S5", "Trend: "+(trend==1?"BULL":trend==-1?"BEAR":"---"), XS, YS+105, trend==1?clrLime:trend==-1?clrRed:clrGray);
}
