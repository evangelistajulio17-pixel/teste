# teste
using System;
using System.Collections.Generic;


namespace TesteDti
{
class Aluno
{
public string Nome;
public double[] Notas = new double[5];
public double Frequencia;


public double CalcularMedia()
{
double soma = 0;
for (int i = 0; i < Notas.Length; i++)
{
soma += Notas[i];
}
return soma / Notas.Length;
}
}


class Program
{
static void Main(string[] args)
{
Console.Write("Informe a quantidade de alunos: ");
int quantidadeAlunos = int.Parse(Console.ReadLine());


List<Aluno> alunos = new List<Aluno>();


for (int i = 0; i < quantidadeAlunos; i++)
{
Console.WriteLine($"\nAluno {i + 1}");


Aluno aluno = new Aluno();


Console.Write("Nome: ");
aluno.Nome = Console.ReadLine();


for (int j = 0; j < 5; j++)
{
Console.Write($"Nota da disciplina {j + 1}: ");
aluno.Notas[j] = double.Parse(Console.ReadLine());
}


Console.Write("Frequência (%): ");
aluno.Frequencia = double.Parse(Console.ReadLine());


alunos.Add(aluno);
}


Console.WriteLine("\nResultado:\n");


for (int i = 0; i < alunos.Count; i++)
{
double mediaAluno = alunos[i].CalcularMedia();
Console.WriteLine($"{alunos[i].Nome} - Média: {mediaAluno:F2} - Frequência: {alunos[i].Frequencia}%");
}


double[] mediaTurma = new double[5];


for (int i = 0; i < 5; i++)
{
double soma = 0;
for (int j = 0; j < alunos.Count; j++)
{
soma += alunos[j].Notas[i];
}
mediaTurma[i] = soma / alunos.Count;
}


Console.WriteLine("\nMédia da turma por disciplina:");
for (int i = 0; i < mediaTurma.Length; i++)
{
Console.WriteLine($"Disciplina {i + 1}: {mediaTurma[i]:F2}");
}


double mediaGeralTurma = 0;
for (int i = 0; i < mediaTurma.Length; i++)
{
mediaGeralTurma += mediaTurma[i];
}
mediaGeralTurma /= mediaTurma.Length;


Console.WriteLine("\nAlunos com média acima da média da turma:");
bool encontrouAlunoMedia = false;
foreach (Aluno aluno in alunos)
{
}
