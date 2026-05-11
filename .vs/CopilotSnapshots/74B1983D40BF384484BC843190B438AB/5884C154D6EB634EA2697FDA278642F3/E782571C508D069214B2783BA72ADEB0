
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Runtime.InteropServices;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using static shmoxd.LOGIN;
using System.Reflection.Emit;
using System.Security.Cryptography;
using System.Diagnostics;
using Memory;

namespace shmoxd
{
    public partial class MAIN : Form
    {
        private const int NumParticles = 25;
        private readonly PointF[] particlePositions = new PointF[NumParticles];
        private readonly PointF[] particleVelocities = new PointF[NumParticles];
        private readonly Random random = new Random();
        private List<Particle> particles;

        Mem BKL = new Mem();

        public MAIN()
        {
            try
            {
                InitializeComponent();
                InitializeParticles();
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error initializing form: {ex.Message}", "Initialization Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void guna2ControlBox1_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }
        private void Form1_Load(object sender, EventArgs e)
        {

        }
        public class Particle
        {
            public PointF Position { get; set; }
            public PointF TargetPosition { get; set; }
            public float Speed { get; set; }
            public int Radius { get; set; }
        }

        private void InitializeParticles()
        {
            try
            {
                for (int i = 0; i < NumParticles; ++i)
                {
                    particlePositions[i] = new PointF(
                        random.Next(Math.Max(1, Width)),
                        random.Next(Math.Max(1, Height))
                    );

                    particleVelocities[i] = new PointF(
                        random.Next(-5, 6),
                        random.Next(-5, 6)
                    );
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error initializing particles: {ex.Message}");
            }
        }




        private PointF Lerp(PointF start, PointF end, double t)
        {
            float x = (float)(start.X + t * (end.X - start.X));
            float y = (float)(start.Y + t * (end.Y - start.Y));
            return new PointF(x, y);
        }



        private void Form1_Paint(object sender, PaintEventArgs e)
        {
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            try
            {
                base.OnPaint(e);
                var g = e.Graphics;
                g.SmoothingMode = System.Drawing.Drawing2D.SmoothingMode.AntiAlias;

                for (int i = 0; i < NumParticles; ++i)
                {
                    for (int j = i + 1; j < NumParticles; ++j)
                    {
                        float dx = particlePositions[j].X - particlePositions[i].X;
                        float dy = particlePositions[j].Y - particlePositions[i].Y;
                        float distance = (float)Math.Sqrt(dx * dx + dy * dy);
                        float opacity = Math.Max(0, 1.0f - (distance / 150.0f));

                        if (opacity > 0.0f)
                        {
                            using (var pen = new Pen(Color.FromArgb((int)(Math.Min(255, opacity * 255)), Color.DarkTurquoise)))
                            {
                                g.DrawLine(pen, particlePositions[i], particlePositions[j]);
                            }
                        }
                    }

                    using (var brush = new SolidBrush(Color.White))
                    {
                        g.FillEllipse(brush, particlePositions[i].X - 3f, particlePositions[i].Y - 3f, 6, 6);
                    }
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error painting: {ex.Message}");
            }
        }

        private void FadeAnimation_Tick(object sender, EventArgs e)
        {
            //  Opacity += .2;
        }



        private void siticoneButton1_Click(object sender, EventArgs e)
        {
        }

        private void panel1_Paint(object sender, PaintEventArgs e)
        {

        }

        private void MAIN_Load(object sender, EventArgs e)
        {
            try
            {
                Size = new Size(1757, 922);
                ANTBT.Visible = true;
                ANTBT.Location = new Point(13, 19);
                OTHBY.Visible = true;
                OTHBY.Location = new Point(13, 71);
                ANTPAN.Visible = true;
                ANTPAN.Location = new Point(183, 122);
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error loading form: {ex.Message}", "Load Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void SECBTN_Click(object sender, EventArgs e)
        {
            ANTBT.Visible = true;
            ANTBT.Location = new Point(13, 19);
            OTHBY.Visible = true;
            OTHBY.Location = new Point(13, 71);
            CHBTN.Visible = false;
            AIMFBTN.Visible = false;
            WOBTN.Visible = false;
            AWMBTN.Visible = false;
            BRBTN.Visible = false;
            PLBTN.Visible = false;
            ANTPAN.Visible = true;
            ANTPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;

        }

        private void AIMBTN_Click(object sender, EventArgs e)
        {
            ANTBT.Visible = false;
            AIMFBTN.Location = new Point(13, 19);
            OTHBY.Visible = false;
            AWMBTN.Location = new Point(13, 71);
            CHBTN.Visible = false;
            AIMFBTN.Visible = true;
            WOBTN.Visible = false;
            AWMBTN.Visible = true;
            BRBTN.Visible = false;
            PLBTN.Visible = false;
            ANTPAN.Visible = false;
            AIMPAN.Location = new Point(183, 122);
            AIMPAN.Visible = true;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void VISBTN_Click(object sender, EventArgs e)
        {
            ANTBT.Visible = false;
            CHBTN.Location = new Point(13, 19);
            OTHBY.Visible = false;
            WOBTN.Location = new Point(13, 71);
            CHBTN.Visible = true;
            AIMFBTN.Visible = false;
            WOBTN.Visible = true;
            AWMBTN.Visible = false;
            BRBTN.Visible = false;
            PLBTN.Visible = false;
            ANTPAN.Visible = false;
            CHPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = true;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void RABTN_Click(object sender, EventArgs e)
        {
            ANTBT.Visible = false;
            BRBTN.Location = new Point(13, 19);
            OTHBY.Visible = false;
            PLBTN.Location = new Point(13, 71);
            CHBTN.Visible = false;
            AIMFBTN.Visible = false;
            WOBTN.Visible = false;
            AWMBTN.Visible = false;
            BRBTN.Visible = true;
            PLBTN.Visible = true;
            ANTPAN.Visible = false;
            RAPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = true;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void ANTBT_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = true;
            ANTPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void OTHBY_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = false;
            BYPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = true;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void PLBTN_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = false;
            PLPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = true;
        }

        private void AIMFBTN_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = false;
            AIMPAN.Location = new Point(183, 122);
            AIMPAN.Visible = true;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void AWMBTN_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = false;
            AWMPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = true;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void CHBTN_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = false;
            CHPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = true;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void WOBTN_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = false;
            WOPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = true;
            PLPAN.Visible = false;
        }

        private void BRBTN_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = false;
            RAPAN.Location = new Point(183, 122);
            AIMPAN.Visible = false;
            RAPAN.Visible = true;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void guna2Button1_Click(object sender, EventArgs e)
        {
            ANTPAN.Visible = false;
            AIMPAN.Visible = false;
            RAPAN.Visible = false;
            AWMPAN.Visible = false;
            BYPAN.Visible = false;
            CHPAN.Visible = false;
            WOPAN.Visible = false;
            PLPAN.Visible = false;
        }

        private void timer1_Tick(object sender, EventArgs e)
        {
            try
            {
                for (int i = 0; i < NumParticles; ++i)
                {
                    particlePositions[i].X += particleVelocities[i].X;
                    particlePositions[i].Y += particleVelocities[i].Y;

                    // Wrap particles around the panel
                    if (particlePositions[i].X < 0)
                        particlePositions[i].X = Width;
                    else if (particlePositions[i].X > Width)
                        particlePositions[i].X = 0;

                    if (particlePositions[i].Y < 0)
                        particlePositions[i].Y = Height;
                    else if (particlePositions[i].Y > Height)
                        particlePositions[i].Y = 0;
                }

                Invalidate();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error in timer: {ex.Message}");
            }
        }

        private async void guna2ToggleSwitch1_CheckedChanged(object sender, EventArgs e)
        {
            try
            {
                string search = "01 20 0C 46 28 75 08 F0 87 FB 10 49 01 22 79 44";
                string replace = "00 20 0C 46 28 75 08 F0 87 FB 10 49 01 22 79 44";
                string search1 = "01 22 79 44 08 F0 B2 FC A8 B1 00 20 4F F0 00 08";
                string replace1 = "00 22 79 44 08 F0 B2 FC A8 B1 00 20 4F F0 00 08";
                string search2 = "79 44 08 F0 B2 FC A8 B1 00 20 4F F0 00 08 B7 F7";
                string replace2 = "01 44 08 F0 B2 FC A8 B1 00 20 4F F0 00 08 B7 F7";
                string search3 = "A7 F1 11 02 07 F8 11 0C 30 46 0D 46 00 F0 16 F8";
                string replace3 = "A0 F1 11 02 07 F8 11 0C 30 46 0D 46 00 F0 16 F8";
                string search4 = "20 46 06 F0 14 FF 9D F8 90 00 00 28 3F F4 7F AF";
                string replace4 = "00 46 06 F0 14 FF 9D F8 90 00 00 28 3F F4 7F AF";
                string search5 = "A0 EB 01 01 0E B9 06 46 28 61 D5 E9 00 2C 80 1B";
                string replace5 = "A0 EB 00 00 0E B9 06 46 28 61 D5 E9 00 2C 80 1B";
                string search6 = "06 46 28 61 D5 E9 00 2C 80 1B AB 68 CD E9 00 C8";
                string replace6 = "00 46 28 61 D5 E9 00 2C 80 1B AB 68 CD E9 00 C8";
                string search7 = "04 46 01 A8 1D F2 02 F8 21 46 4F F4 DC 62 1D F2";
                string replace7 = "00 46 01 A8 1D F2 02 F8 21 46 4F F4 DC 62 1D F2";
                string search8 = "80 1B AB 68 CD E9 00 C8 02 90 20 46 CB F7 4F FF";
                string replace8 = "00 1A AB 68 CD E9 00 C8 02 90 20 46 CB F7 4F FF";
                string search9 = "20 46 CB F7 4F FF 04 B0 5D F8 04 8B F0 BD 00 BF";
                string replace9 = "00 46 CB F7 4F FF 04 B0 5D F8 04 8B F0 BD 00 BF";
                string search10 = "5D F8 04 8B F0 BD 00 BF 2B 47 27 00 F0 B5 03 AF";
                string replace10 = "5D F8 04 0B F0 BD 00 BF 2B 47 27 00 F0 B5 03 AF";
                string search11 = "79 44 0A F6 DD FF 31 46 30 70 84 F8 00 B0 00 28";
                string replace11 = "01 44 0A F6 DD FF 31 46 30 70 84 F8 00 B0 00 28";
                string search12 = "01 24 70 B9 10 20 2D F0 1D FC 3F 49 00 22 30 60";
                string replace12 = "00 24 70 B9 10 20 2D F0 1D FC 3F 49 00 22 30 60";
                string search13 = "79 44 04 F2 A3 FF 1D 48 00 21 E1 63 01 21 78 44";
                string replace13 = "01 44 04 F2 A3 FF 1D 48 00 21 E1 63 01 21 78 44";
                string search14 = "7A 44 0B 68 40 F9 CF 0A 5E 1C 0E 60 10 21 0A F2";
                string replace14 = "02 44 0B 68 40 F9 CF 0A 5E 1C 0E 60 10 21 0A F2";
                string search15 = "20 46 04 B0 5D F8 04 BB F0 BD 06 46 03 E0 06 46";
                string replace15 = "00 46 04 B0 5D F8 04 BB F0 BD 06 46 03 E0 06 46";

                if (Process.GetProcessesByName("HD-Player").Length == 0)
                {
                    PID.Text = "Status: Open Emulator";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                    return;
                }

                PID.Text = "Status: ByPass AntiCheat Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");

                if (processes?.Length > 0)
                {
                    BKL?.OpenProcess(processes[0].Id);

                    var cu = await BKL.AoBScan(search, writable: true);
                    var cu1 = await BKL.AoBScan(search1, writable: true);
                    var cu2 = await BKL.AoBScan(search2, writable: true);
                    var cu3 = await BKL.AoBScan(search3, writable: true);
                    var cu4 = await BKL.AoBScan(search4, writable: true);
                    var cu5 = await BKL.AoBScan(search5, writable: true);
                    var cu6 = await BKL.AoBScan(search6, writable: true);
                    var cu7 = await BKL.AoBScan(search7, writable: true);
                    var cu8 = await BKL.AoBScan(search8, writable: true);
                    var cu9 = await BKL.AoBScan(search9, writable: true);
                    var cu10 = await BKL.AoBScan(search10, writable: true);
                    var cu11 = await BKL.AoBScan(search11, writable: true);
                    var cu12 = await BKL.AoBScan(search12, writable: true);
                    var cu13 = await BKL.AoBScan(search13, writable: true);
                    var cu14 = await BKL.AoBScan(search14, writable: true);
                    var cu15 = await BKL.AoBScan(search15, writable: true);

                    bool isPatched = false;

                    if (cu?.Count() > 0)
                    {
                        foreach (var address in cu)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        isPatched = true;
                    }
                    if (cu1?.Count() > 0)
                    {
                        foreach (var address in cu1)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace1);
                        }
                        isPatched = true;
                    }
                    if (cu2?.Count() > 0)
                    {
                        foreach (var address in cu2)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace2);
                        }
                        isPatched = true;
                    }
                    if (cu3?.Count() > 0)
                    {
                        foreach (var address in cu3)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace3);
                        }
                        isPatched = true;
                    }
                    if (cu4?.Count() > 0)
                    {
                        foreach (var address in cu4)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace4);
                        }
                        isPatched = true;
                    }
                    if (cu5?.Count() > 0)
                    {
                        foreach (var address in cu5)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace5);
                        }
                        isPatched = true;
                    }
                    if (cu6?.Count() > 0)
                    {
                        foreach (var address in cu6)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace6);
                        }
                        isPatched = true;
                    }
                    if (cu7?.Count() > 0)
                    {
                        foreach (var address in cu7)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace7);
                        }
                        isPatched = true;
                    }
                    if (cu8?.Count() > 0)
                    {
                        foreach (var address in cu8)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace8);
                        }
                        isPatched = true;
                    }
                    if (cu9?.Count() > 0)
                    {
                        foreach (var address in cu9)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace9);
                        }
                        isPatched = true;
                    }
                    if (cu10?.Count() > 0)
                    {
                        foreach (var address in cu10)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace10);
                        }
                        isPatched = true;
                    }
                    if (cu11?.Count() > 0)
                    {
                        foreach (var address in cu11)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace11);
                        }
                        isPatched = true;
                    }
                    if (cu12?.Count() > 0)
                    {
                        foreach (var address in cu12)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace12);
                        }
                        isPatched = true;
                    }
                    if (cu13?.Count() > 0)
                    {
                        foreach (var address in cu13)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace13);
                        }
                        isPatched = true;
                    }
                    if (cu14?.Count() > 0)
                    {
                        foreach (var address in cu14)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace14);
                        }
                        isPatched = true;
                    }
                    if (cu15?.Count() > 0)
                    {
                        foreach (var address in cu15)
                        {
                            BKL?.WriteMemory(address.ToString("X"), "bytes", replace15);
                        }
                        isPatched = true;
                    }

                    PID.Text = isPatched ? "Status: ByPass Applied Successfully" : "Status: No Patches Found";
                    PID.ForeColor = isPatched ? Color.Green : Color.Yellow;
                }
            }
            catch (Exception ex)
            {
                PID.Text = $"Status: Error - {ex.Message}";
                PID.ForeColor = Color.Red;
                MessageBox.Show($"Error during bypass: {ex.Message}", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void guna2ToggleSwitch2_CheckedChanged(object sender, EventArgs e)
        {
            PID.Text = ("Status: In Coming");
            PID.ForeColor = Color.Red;
            Console.Beep(2000, 400);
        }

        private async void guna2ToggleSwitch3_CheckedChanged(object sender, EventArgs e)
        {
            string search = "DC 52 39 BD 27 C1 8B 3C C0 D0 F8 B9";
            string replace = "00 00 00 3E 0A D7 23 3D D2 A5 F9 BC";
            string search1 = "63 71 B0 BD 90 98 74 BB 00 00 80 B3";
            string replace1 = "CD DC 79 44 90 98 74 BB 00 00 80 B3";
            string search2 = "7B F9 6C BD 58 34 09 BB B0 60 BE BA";
            string replace2 = "CD DC 79 44 58 34 09 BB B0 60 BE BA";
            string search3 = "54 1B 87 BD 90 C6 D7 BA 80 54 99 B9";
            string replace3 = "CD DC 79 44 90 C6 D7 BA 80 54 99 B9";
            string search4 = "71 02 87 BD 90 FD D7 BA 40 18 98 39";
            string replace4 = "CD DC 79 44 90 FD D7 BA 40 18 98 39";

            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Aim Body Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);
                    IEnumerable<long> cu1 = await BKL.AoBScan(search1, writable: true);
                    IEnumerable<long> cu2 = await BKL.AoBScan(search2, writable: true);
                    IEnumerable<long> cu3 = await BKL.AoBScan(search3, writable: true);
                    IEnumerable<long> cu4 = await BKL.AoBScan(search4, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                    if (cu1 != null)
                    {
                        foreach (var address in cu1)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace1);
                        }
                        k = true;
                    }
                    if (cu2 != null)
                    {
                        foreach (var address in cu2)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace2);
                        }
                        k = true;
                    }
                    if (cu3 != null)
                    {
                        foreach (var address in cu3)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace3);
                        }
                        k = true;
                    }
                    if (cu4 != null)
                    {
                        foreach (var address in cu4)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace4);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: Aim Body Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch6_CheckedChanged(object sender, EventArgs e)
        {
            string search = "10 8C BD E8 00 00 7A 44 F0 48 2D E9 10 B0 8D E2 02 8B 2D ED 08 D0 4D E2 00 50 A0 E1";
            string replace = "10 8C BD E8 00 00 7A 00 F0 48 2D E9 10 B0 8D E2 02 8B 2D ED 08 D0 4D E2 00 50 A0 E1";


            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: NoRecoil Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: NoRecoil Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }

        }

        private async void guna2ToggleSwitch21_CheckedChanged(object sender, EventArgs e)
        {
            string search = "66 00 00 EB 00 0A B7 EE 10 0A 01 EE 00 0A 31 EE 10 5A 01 EE 00 0A 21 EE 10 0A 10 EE 30 88 BD E8 F0 48 2D E9";
            string replace = "FF 02 44 E3 00 0A B7 EE 10 0A 01 EE 00 0A 31 EE 10 5A 01 EE 00 0A 21 EE 10 0A 10 EE 30 88 BD E8 F0 48 2D E9";

            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Fast Fire Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: Fast Fire Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }


        private async void guna2ToggleSwitch24_CheckedChanged(object sender, EventArgs e)
        {
            string search = "01 50 00 43 05 00 A0 E1 04 8B BD EC 30 88 BD E8";
            string replace = "00";

            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Fast Switch Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: Fast Switch Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }

        }

        private void guna2ToggleSwitch20_CheckedChanged(object sender, EventArgs e)
        {
            PID.Text = ("Status: In Coming");
            PID.ForeColor = Color.Red;
            Console.Beep(2000, 400);
        }

        private async void guna2ToggleSwitch25_CheckedChanged(object sender, EventArgs e)
        {
            string search = "66 00 00 EB 00 0A B7 EE 10 0A 01 EE 00 0A 31 EE 10 5A 01 EE 00 0A 21 EE 10 0A 10 EE 30 88 BD E8 F0 48 2D E9";
            string replace = "00";
            string search1 = "CD CC 4C 3E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00";
            string replace1 = "00 00 80 BF";
            string search2 = "? ? ? 3F 00 00 80 3E 00 00 00 00 ? ? ? ? ? ? ? ? ? ? ? ? ? ? ? ? ? ? ? ? 00 00 00 00 00 00 00 00 00 00 80 3F";
            string replace2 = "EC 51 B8 0A 8F C2 F5 0C";
            string search3 = "01 50 00 43 05 00 A0 E1 04 8B BD EC 30 88 BD E8";
            string replace3 = "00";
            string search4 = "1E FF 2F E1 38 10 80 E5 1E FF 2F E1 3C 00 90 E5 1E FF 2F E1 3C 10 80 E5 1E FF 2F E1";
            string replace4 = "1E FF 2F E1 38 10 80 E5 1E FF 2F E1 00 00 A0 E3 1E FF 2F E1 3C 10 80 E5 1E FF 2F E1";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Macro Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);
                    IEnumerable<long> cu1 = await BKL.AoBScan(search1, writable: true);
                    IEnumerable<long> cu2 = await BKL.AoBScan(search2, writable: true);
                    IEnumerable<long> cu3 = await BKL.AoBScan(search3, writable: true);
                    IEnumerable<long> cu4 = await BKL.AoBScan(search4, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                    if (cu1 != null)
                    {
                        foreach (var address in cu1)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace1);
                        }
                        k = true;
                    }
                    if (cu2 != null)
                    {
                        foreach (var address in cu2)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace2);
                        }
                        k = true;
                    }
                    if (cu3 != null)
                    {
                        foreach (var address in cu3)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace3);
                        }
                        k = true;
                    }
                    if (cu4 != null)
                    {
                        foreach (var address in cu4)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace4);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: Macro Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }

        }

        private async void guna2ToggleSwitch8_CheckedChanged(object sender, EventArgs e)
        {
            string search = "8D E5 08 60 8D E5 82 00 8D E8 10 17 02 E3 3C FF 2F E1";
            string replace = "8D E5 08 60 8D E5 82 00 8D E8 10 17 02 E3 00 F0 20 E3";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: ByPass WallHack Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: ByPass WallHack Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch23_CheckedChanged(object sender, EventArgs e)
        {
            string search = "ac c5 27 37 30 48 2d e9 01 40 a0 e1 20 10 9f e5 00 50 a0 e1 1c 00 94 e5 01 10 8f e0 15 e9 fb eb 4c 20 84 e2 00 10 a0 e1 05 00 a0";
            string replace = "a4 70 7d 3f 30 48 2d e9 01 40 a0 e1 20 10 9f e5 00 50 a0 e1 1c 00 94 e5 01 10 8f e0 15 e9 fb eb 4c 20 84 e2 00 10 a0 e1 05 00 a0";


            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Magic Bullet V1 Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: Magic Bullet V1 Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch4_CheckedChanged(object sender, EventArgs e)
        {
            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Open Emulator...";
                Console.Beep(2000, 400);

            }
            else
            {
                // label1.Visible = true;
                // loading.Start();
                Int32 proc = Process.GetProcessesByName("HD-Player")[0].Id;
                BKL.OpenProcess(proc);


                IEnumerable<long> AoBScanResults = await BKL.AoBScan("FF FF FF FF 00 00 00 00 00 00 00 00 00 00 00 00 ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? 00 00 00 00   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 A5 43 00 00 00 00", false, true);

                long SingleAoBScanResult = AoBScanResults.FirstOrDefault();
                var FinalResult = SingleAoBScanResult;
                var FinalResult2 = FinalResult + 0x4;


                uint intValue = 0x90909090;
                uint intValue2 = 0x9090907E;
                byte[] intBytes = BitConverter.GetBytes(intValue);
                byte[] intBytes2 = BitConverter.GetBytes(intValue2);
                Array.Reverse(intBytes2);
                Array.Reverse(intBytes);
            }
        }

        private async void guna2ToggleSwitch11_CheckedChanged(object sender, EventArgs e)
        {
            string search = "00 00 00 00 3f 00 00 80 3e";
            string replace = "00 ec 51 b8 3d 8f c2 f5 3c";

            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Fast Switch Awm Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: Fast Switch Awm Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }

        }

        private async void guna2ToggleSwitch5_CheckedChanged(object sender, EventArgs e)
        {
            string search = "00 00 20 42 00 00 40 40 00 00 70 42 0A D7 A3 3B 0A D7 A3 3B";
            string replace = "40 e0 b1 ff ff e0 b1 ff ff e0 b1 ff ff e0 b1 ff ff e0 b1 ff ff 00 00 00 00 00 00 f0 41 00 00 48 42 00 00 00 3f 33 33 13 40 00 00 b0 3f 00 00 80 3f 01 00 00";


            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Aim Fov Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: Aim Fov Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch12_CheckedChanged(object sender, EventArgs e)
        {
            string search = "40 CD CC 8C 3F 8F C2 F5 3C CD CC CC 3D 07 00 00 00 00 00 00 00 00 00 00 00 00 00 F0 41 00 00 48 42 00 00 00 3F 33 33 13 40 00 00 B0 3F 00 00 80 3F 01 00 00";
            string replace = "40 E0 B1 FF FF E0 B1 FF FF E0 B1 FF FF E0 B1 FF FF E0 B1 FF FF 00 00 00 00 00 00 F0 41 00 00 48 42 00 00 00 3F 33 33 13 40 00 00 B0 3F 00 00 80 3F 01 00 00";

            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Awm Scope Fov Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: Awm Scope Fov Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch13_CheckedChanged(object sender, EventArgs e)
        {
            string search = "07 00 00 00 00 00 00 00 00 00 00 00 00 00 F0 41 00 00 48 42 00 00 00 3F 33 33 13 40 00 00 B0 3F 00 00 80 3F 01 00 00 00 ?? ?? ?? ?? ?? ?? ?? ?? 00";
            string replace = "07 00 00 00 E0 B1 FF FF 00 00 00 00 00 00 F0 41";

            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Aim Awm Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }

                if (k)
                {
                    PID.Text = "Status: Aim Awm Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private void guna2Panel12_Paint(object sender, PaintEventArgs e)
        {

        }

        private async void guna2ToggleSwitch22_CheckedChanged(object sender, EventArgs e)
        {
            string search = "47 7B 5A BD AE 57 66 BB 5C 1F 48 BA 1B C0 CF 3B 9C FB 28 3D A2 B1 17 BD E4 99 7F 3F 04 00 80 3F 00 00 80 3F FE FF 7F 3F";
            string replace = "8D 07 74 3F AE 57 66 BB 5C 1F 48 BA 1B C0 CF 3B 9C FB 28 3D A2 B1 17 BD E4 99 7F 3F 00 00 60 41 00 00 60 41 00 00 60 41";
            string search1 = "4C 7B 5A BD 0A 57 66 BB 1E 21 48 BA 2A C2 CF 3B 96 FB 28 3D E8 B1 17 BD E3 99 7F 3F 04 00 80 3F 01 00 80 3F FC FF 7F 3F";
            string replace1 = "1B 0E 74 3F AE 57 66 BB 5C 1F 48 BA 1B C0 CF 3B 9C FB 28 3D A2 B1 17 BD E4 99 7F 3F 00 00 60 41 00 00 60 41 00 00 60 41";
            string search2 = "10 00 00 00 62 00 6F 00 6E 00 65 00 5F 00 4C 00 65 00 66 00 74 00 5F 00 57 00 65 00 61 00 70 00 6F 00 6E 00";
            string replace2 = "10 00 00 00 62 00 6F 00 6E 00 65 00 5F 00 53 00 70 00 69 00 6E 00 65 00 00 00 00 00 00 00 00 00 00 00 00 00";
            string search3 = "23 AA A6 B8 46 0A CD 70";
            string replace3 = "23 AA A6 B8 B2 F7 1F A4";
            string search4 = "00 00 40 3F 00 00 80 3F 00 00 40 3F 33 33 33 40";
            string replace4 = "00 00 80 3F 00 00 40 3F 33 33 33 40";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Magic Bullet V2 Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);
                    IEnumerable<long> cu1 = await BKL.AoBScan(search1, writable: true);
                    IEnumerable<long> cu2 = await BKL.AoBScan(search2, writable: true);
                    IEnumerable<long> cu3 = await BKL.AoBScan(search3, writable: true);
                    IEnumerable<long> cu4 = await BKL.AoBScan(search4, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                    if (cu1 != null)
                    {
                        foreach (var address in cu1)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace1);
                        }
                        k = true;
                    }
                    if (cu2 != null)
                    {
                        foreach (var address in cu2)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace2);
                        }
                        k = true;
                    }
                    if (cu3 != null)
                    {
                        foreach (var address in cu3)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace3);
                        }
                        k = true;
                    }
                    if (cu4 != null)
                    {
                        foreach (var address in cu4)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace4);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: Magic Bullet V2 Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch10_CheckedChanged(object sender, EventArgs e)
        {
            string search = "82 00 8D E8 10 17 02 E3 3C FF 2F E1 00 00 58 E3 01 00 00 1A";
            string replace = "82 00 8D E8 10 17 02 E3 00 00 00 00 00 00 58 E3 01 00 00 1A";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: ByPass Speed Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: ByPass Speed Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch9_CheckedChanged(object sender, EventArgs e)
        {
            string search = "34 FF 2F E1 09 00 A0 E1 D3 9B FE EB 00 60 A0 E1 00 00 56 E3 BD 00 00 0A A4 0F 9F E5";
            string replace = "E3 20 F0 00";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: ByPass Camera Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: ByPass Camera Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch28_CheckedChanged(object sender, EventArgs e)
        {
            string search = "00 00 50 40 33 33 B3 3F 33 33 F3 3F CD CC 4C 3F";
            string replace = "66 66 BA 40 33 33 B3 3F 33 33 F3 3F CD CC 4C 3F";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Speed Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: Speed Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch29_CheckedChanged(object sender, EventArgs e)
        {
            string search = "AE 47 81 3F AE 47 81 3F AE 47 81 3F AE 47 81 3F 00 1A B7 EE DC 3A 9F ED";
            string replace = "00 00 EF C1 AE 47 81 3F AE 47 81 3F AE 47 81 3F 00 1A B7 EE DC 3A 9F ED";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: WallHack Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: WallHack Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch27_CheckedChanged(object sender, EventArgs e)
        {
            string search = "00 00 80 3F 00 00 00 00 00 00 00 00 00 00 80 BF 00 00 80 7F";
            string replace = "00 00 40 40";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Camera Up Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: Camera Up Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch26_CheckedChanged(object sender, EventArgs e)
        {
            string search = "DB 0F 49 40 10 2A 00 EE 00 10 80 E5 10 3A 01 EE";
            string replace = "DB 0F AA 40 10 2A 00 EE 00 10 80 E5 10 3A 01 EE";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Camera FOV Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: Camera FOV Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch19_CheckedChanged(object sender, EventArgs e)
        {
            string search = "A4 70 7D 3F 3A CD 13 3F 0A D7 23 3C BD 37 86 35";
            string replace = "A4 70 7D 3F 3A CD 13 3F 0A D7 23 3C 00 00 80 BF";
            string search1 = "00 00 51 E3 04 10 91 15";
            string replace1 = "00 20 A0 E3 04 10 91 15";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: Black Sky Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);
                    IEnumerable<long> cu1 = await BKL.AoBScan(search1, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                    if (cu1 != null)
                    {
                        foreach (var address in cu1)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace1);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: Black Sky Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch18_CheckedChanged(object sender, EventArgs e)
        {
            string search = "70 4C 2D E9 10 B0 8D E2 01 40 A0 E1 00 50 A0 E1 A9 02 05 E3 00 10 A0 E3 53 65 01 EB 01 00 50 E3";
            string replace = "01 00 A0 E3 1E FF 2F E1";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: V Badge Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: V Badge Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private async void guna2ToggleSwitch17_CheckedChanged(object sender, EventArgs e)
        {
            string search = "54 00 9F E5 00 10 9F E7 00 00 51 E3 00 00 00 0A 11 FF 2F E1 10 4C 2D E9 08 B0 8D E2 3C 00 8F E2 4B 29 00 EB 00 10 A0 E1";
            string replace = "00 00 A0 E3 1E FF 2F E1 00 00 51 E3 00 00 00 0A 11 FF 2F E1 10 4C 2D E9 08 B0 8D E2 3C 00 8F E2 4B 29 00 EB 00 10 A0 E1";
            bool k = false;

            if (Process.GetProcessesByName("HD-Player").Length == 0)
            {
                PID.Text = "Status: Open Emulator";
                PID.ForeColor = Color.Red;
                Console.Beep(2000, 400);
            }
            else
            {
                BKL.OpenProcess("HD-Player");
                PID.Text = "Status: HD Map Applying...";
                PID.ForeColor = Color.White;
                Process[] processes = Process.GetProcessesByName("HD-Player");
                if (processes.Length != 0)
                {
                    BKL.OpenProcess(processes[0].Id);

                    IEnumerable<long> cu = await BKL.AoBScan(search, writable: true);

                    if (cu != null)
                    {
                        foreach (var address in cu)
                        {
                            BKL.WriteMemory(address.ToString("X"), "bytes", replace);
                        }
                        k = true;
                    }
                }
                if (k)
                {
                    PID.Text = "Status: HD Map Applied";
                    PID.ForeColor = Color.DarkTurquoise;
                    Console.Beep(400, 300);
                }
                else
                {
                    PID.Text = "Status: Applied Failed";
                    PID.ForeColor = Color.Red;
                    Console.Beep(2000, 400);
                }
            }
        }

        private void guna2Panel14_Paint(object sender, PaintEventArgs e)
        {

        }

        private void guna2HtmlLabel26_Click(object sender, EventArgs e)
        {

        }

        private void guna2ToggleSwitch16_CheckedChanged(object sender, EventArgs e)
        {

        }

        private void guna2ToggleSwitch14_CheckedChanged(object sender, EventArgs e)
        {

        }
    }
}
