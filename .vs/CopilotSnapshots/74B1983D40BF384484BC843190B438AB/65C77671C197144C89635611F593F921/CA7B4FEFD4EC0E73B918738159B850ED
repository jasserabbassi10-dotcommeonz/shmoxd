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
using Login;
using System.Reflection.Emit;
using System.Security.Cryptography;

namespace shmoxd
{
    public partial class LOGIN : Form
    {
        private const int NumParticles = 25;
        private readonly PointF[] particlePositions = new PointF[NumParticles];
        private readonly PointF[] particleVelocities = new PointF[NumParticles];
        private readonly Random random = new Random();
        private List<Particle> particles;

        public LOGIN()
        {
            InitializeComponent();
            KeyAuthApp.init();
            InitializeParticles();
        }

        public static api KeyAuthApp = new api(
    name: "free fire", // Application Name
    ownerid: "bnDdtPL5aR", // Owner ID
    secret: "39e8fa95b83ccfe8c2e5041adc28047912528c1fe8f79e464a8f14a0da84db25", // Application Secret
    version: "1.0" // Application Version /*
                   //path: @"Your_Path_Here" // (OPTIONAL) see tutorial here https://www.youtube.com/watch?v=I9rxt821gMk&t=1s
);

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
            for (int i = 0; i < NumParticles; ++i)
            {
                particlePositions[i] = new PointF(
                    random.Next(Width),
                    random.Next(Height)
                );

                particleVelocities[i] = new PointF(
                    random.Next(-5, 6),
                    random.Next(-5, 6)
                );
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
            base.OnPaint(e);
            var g = e.Graphics;

            for (int i = 0; i < NumParticles; ++i)
            {
                for (int j = i + 1; j < NumParticles; ++j)
                {
                    float distance = (float)Math.Sqrt(Math.Pow(particlePositions[j].X - particlePositions[i].X, 2) +
                                                      Math.Pow(particlePositions[j].Y - particlePositions[i].Y, 2));
                    float opacity = 1.0f - (distance / 150.0f);

                    if (opacity > 0.0f)
                    {
                        using (var pen = new Pen(Color.FromArgb((int)(opacity * 255), Color.DarkTurquoise)))
                        {
                            g.DrawLine(pen, particlePositions[i], particlePositions[j]);
                        }
                    }
                }

                using (var brush = new SolidBrush(Color.White))
                {
                    g.FillEllipse(brush, particlePositions[i].X - 0.5f, particlePositions[i].Y - 3f, 6, 6);
                }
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

        private void label1_Click(object sender, EventArgs e)
        {

        }

        private void guna2ToggleSwitch1_CheckedChanged(object sender, EventArgs e)
        {

        }

        private void guna2ControlBox1_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }

        private void guna2Button1_Click(object sender, EventArgs e)
        {
            MAIN HM = new MAIN();
            HM.Show();
            this.Hide();
        }

        private void timer1_Tick(object sender, EventArgs e)
        {
            for (int i = 0; i < NumParticles; ++i)
            {
                particlePositions[i].X += particleVelocities[i].X;
                particlePositions[i].Y += particleVelocities[i].Y;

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

        private void guna2HtmlLabel1_Click(object sender, EventArgs e)
        {

        }

        private void guna2HtmlLabel1_Click_1(object sender, EventArgs e)
        {

        }
    }
}
